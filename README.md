lighthouse-role
=========

Role for downloading repository from GitHub and setting at host

Requirements
------------

Ansible >= 2.7 (It might work on previous versions, but we cannot guarantee it)

Git

Role Variables
--------------

Name | Default Value | Descripton
:--- |:-----:| -------:
lighthouse_vcs | https://github.com/VKCOM/lighthouse.git | Repository link at GitHub
lighthouse_location_dir |	/home/mike/lighthouse		 |	Installation directory at host

Dependencies
------------

Nginx

Example Playbook
----------------

Including an example of how to use your role (for instance, with variables passed in as parameters) is always nice for users too:

    - hosts: lighthouse-vm
      roles:
        - lighthouse-role
        
      pre_tasks:
        - name: Lighthouse | Install dependencies
          become: true
          ansible.builtin.yum:
            name: git
            state: present

License
-------

BSD

Author Information
------------------

Mike White
