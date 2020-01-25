# Setting up Indico for a NOG

Indico can't be configured through the ISPConfig admin panel. This needs to be done using SSH. The following examples are for `ugnog`, please adjust:

- SSH to `indico.nogalliance.org`
- `sudo -u indico -i`
- `cp -av _tpl ugnog`
- `cd etc`
- `cp _tpl_oauth.conf ugnog.conf`
