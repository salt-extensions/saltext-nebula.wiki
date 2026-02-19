Either pip install the saltext, or pull in each component of the module via gitfs and distribute to both minion and master.

Add /etc/salt/master.d/nebula.conf. This is used to configure the saltext-nebula extension, it needs to know where to find the nebula CA and the credential to use to issue certificates from it.
```
# Nebula runner configuration
nebula.cert_dir: /etc/nebula/certs
nebula.ca_key: /etc/nebula/ca/ca.key
nebula.ca_crt: /etc/nebula/ca/ca.crt
nebula.salt_cert_dir: /srv/salt/nebula/certs

# CA configuration
nebula.ca_name: "nebula"
nebula.ca_duration: "87600h"      # 10 years default for CA
nebula.ca_encrypt: true
nebula.ca_passphrase: "REDACTED"
```

Finally, create an initial pillar definition. saltext-nebula needs both a common configuration that defines generic nebula settings, and some bit of information about each node in the mesh. For the sake or brevity we'll assume a stack configuration of 1 set of common rules, and 1 node in the mesh.

Create /srv/pillar/nebula/common.sls, this defines where your lighthouses are, what DNS name to use for issued certs, and what remote allowed networks exist. Additionally, common firewall rules could be defined here.
```
nebula:
  # Global network settings
  lighthouse_port: 4242
  listen_port: 0
  network_cidr: "10.10.10.0/24"
  dns_name: "nebula"

  remote_allow_list:
    '0.0.0.0/0': true
    '::/0': false # disable advertisement of IPv6
    '169.254.0.0/16': false # link-local

  # Lighthouse definitions
  lighthouses:
    lighthouse01:
      nebula_ip: "10.10.10.1"
      public_ip: "wan.ip.of.lighthouse"
```

Next create a per system pillar configuration /srv/pillar/nebula/web01.sls
```
nebula:
  hosts:
    web01:
      ip: "10.10.10.123"
      groups:
        - "web"
        - "zabbix"
      local_allow_list:
        '0.0.0.0/0': true
      duration: "17532h" # 2yrs

      firewall:
        inbound:
          # Zabbix agent
          - port: 10050
            proto: tcp
            groups: ["zabbix-server"]
            description: "Zabbix agent"
            
          - port: 22
            proto: tcp
            groups: ["admin"]
            description: "SSH from management systems"

          - port: 80
            proto: tcp
            groups: ["load-balancers"]
            description: "allow HTTP in from load balancers"
            
          - port: 443
            proto: tcp
            groups: ["load-balancer"]
            description: "allow HTTPS in from load balancers"

          # ICMP
          - port: any
            proto: icmp
            group: any

        outbound:
          - port: any
            proto: any
            group: any
            description: "Allow any outbound"
```

Finally add the pillar definitions to your /srv/pillar/top.sls
```
base:
  '*':
    - nebula.common
  'web01':
     - nebula.web01
```

Once configured, reload the salt master and refresh the gitfs back end.
```
rc-service salt-master restart

# Clear the gitfs cache and force refresh it
salt-run fileserver.clear_cache backend=gitfs
salt-run fileserver.update backend=gitfs

# Sync the modules & pillar to target minions
salt web01 saltutil.sync_all

From here you can initialize you nebula ca and issue certificates

# Initialize the nebula ca
salt-run ca.init

# Generate a new nebula certificate using pillar definition
salt-run nebula.get_certificate minion_id=web01
```

Once generated you could distribute and configure manually if you wanted, or use saltext-nebula's state features to create a simple installation state. Saltext-nebula has a slew of installation detection features that are designed to make writing system agnostic states easier. Generally, the below example is applicable for deploying to Alpine, Debian, or Windows based systems with the small caveat of obvious system specific changes. You would not cmd.run 'apk add nebula' on a Debian machine, you cannot create groups on Windows the same way as Linux. Outside of these scenarios which involve limitations of other salt modules the state is more or less the same.

```
# Install Nebula
nebula_package:
  cmd.run:                                                                                  
    - name: apk add nebula

#  Validate & distribute nebula certificate from master
nebula_certificates:
  nebula.certificates_present:
    - name: nebula_certs_{{ grains['id'] }}
    - minion_id: {{ grains['id'] }}
    - auto_renew: true
    - renewal_threshold_days: 30
    - backup_old_certs: true
    - validate_after_deploy: true

# Display certificate information  
show_certificate_info:
  nebula.certificate_info:
    - name: cert_info_{{ grains['id'] }}
    - require:
      - nebula: nebula_certificates

# Fetch installation information
{% set nebula = salt['nebula.detect_paths']() %}
{% set config = salt['nebula.build_config']() %}

# Ensure nebula directories exist
nebula_config_dir:
  file.directory:
    - name: {{ nebula.config_dir }}
    - user: {{ nebula.user }}
    - group: {{ nebula.group }}
    - mode: {{ nebula.dir_mode }}
    - makedirs: True

# Generate /etc/nebula/nebula.yml from pillar data
nebula_config_file:
  file.serialize:
    - name: {{ nebula.config_file }}
    - dataset: {{ config | tojson }}
    - formatter: yaml
    - user: {{ nebula.user }}
    - group: {{ nebula.group }}
    - mode: {{ nebula.file_mode }}
    - require:
      - file: nebula_config_dir

# Validate that the generate nebula config is valid
nebula_config_validate:
  module.run:
    - nebula.validate_config: []
    - onchanges:
      - file: nebula_config_file

# Enable the nebula service
nebula_service_enable:
  module.run:
    - nebula.service_enable: []

# And watch it for restarts if the config changes
nebula_service:
  module.run:
    - nebula.service_restart: []
    - onchanges:
      - file: nebula_config_file
      - nebula: nebula_certificates
    - require:
      - module: nebula_service_enable

Once written you should be able to

# Deploy the nebula configuration, certificates, firewall definition, etc.
salt web01 state.apply nebula

# And then confirm the minion can reach the lighthouse
salt web01 nebula.test_connectivity
```