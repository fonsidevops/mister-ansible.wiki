## Changes can be made and used in a configuration file which will be processed in the following order:

* ANSIBLE_CONFIG (an environment variable)
* ansible.cfg (in the current directory)
* .ansible.cfg (in the home directory)
* /etc/ansible/ansible.cfg

## Ansible also allows configuration of settings via environment variables. If these environment variables are set, they will override any setting loaded from the configuration file. 

**https://github.com/ansible/ansible/blob/devel/lib/ansible/constants.py**

## Actions are pieces of code in ansible that enable things like module execution, templating, and so forth.


ask_pass=True

ask_sudo_pass=True

ask_vault_pass=True

display_args_to_stdout=False

no_log: True ---> use this for passwords for example

executable = /bin/bash

force_color = 1

force_handlers = True !!!!!!!!!

gathering = smart

inventory = /etc/ansible/hosts

jinja2_extensions = jinja2.ext.do,jinja2.ext.i18n

library = /usr/share/ansible - default location ansible looks to find modules

local_tmp = $HOME/.ansible/tmp

log_path=/var/log/ansible.log - This behavior is not on by default. Note that ansible will, without this setting, record module arguments called to the syslog of managed machines. 

module_lang = en_US.UTF-8

hosts=*

remote_user = root

retry_files_enabled = False

sudo_user=root

vault_password_file = /path/to/vault_password_file

become=True

become_method=su

become_user=root

become_ask_pass=True