To use the 03_multi_group.yml, you will need the following:
1. An inventory.ini with groups for app and db (application server & a db server)
2. You will need a SSH-file, and specify the correct path in inventory.ini
3. Be in the same directory as your playbook, or refer to it.
4. Start it with: ansible-playbook 03_multi_group.yml