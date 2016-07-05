After installation via git one has to create /.cif.yml within the root directory.

If not error : Unable to read /root/.cif.yml will fire.


# ~/.cif.yml
client:
  remote: https://ipaddressorhostname
  token: token

Once done in the search options no need to include Token (--token) or Remote (--remote)

If SSL error is coming - include --no-verify-ssl

- cif --no-verify-ssl -q {observable}