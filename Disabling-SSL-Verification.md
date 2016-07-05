One can disable SSL verification for shorter query and don't have to use --no-verify-ssl in the query.

Has to change following files:

1. /usr/local/lib/python2.7/dist-packages/requests/clients.py - Line 35 - change from verify_ssl=True to verify_ssl=False
2. /usr/local/lib/python2.7/dist-packages/requests/sessions.py - Line 325 - change from self.verify=True to self.verify=False

FL
