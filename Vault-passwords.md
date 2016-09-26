### Vault password

1. Create a new encrypted data file `ansible-vault create foo.yml`

2. Editing encrypted files `ansible-vault edit foo.yml`

3. Rekeying encrypted files `ansible-vault rekey foo.yml bar.yml baz.yml`

4. Encrypting unencrypted files `ansible-vault encrypt foo.yml bar.yml baz.yml`

5. Decrypting encrypted files `ansible-vault decrypt foo.yml bar.yml baz.yml`

6. Viewing encrypted files(without editing) `ansible-vault view foo.yml bar.yml baz.yml`

7. Running a playbook with vault `ansible-playbook site.yml --ask-vault-pass`

**Alternatively, passwords can be specified with a file or a script.**

`ansible-playbook site.yml --vault-password-file ~/.vault_pass.txt`

`ansible-playbook site.yml --vault-password-file ~/.vault_pass.py`

Speeding up vault operations with cryptography. `pip install cryptography`

When you run a project with ansible you need to have vault_password file on instance. For example local or jenkins instance. 

It's cool to generate some shell scripts which contains commands for encrypting/decrypting files.