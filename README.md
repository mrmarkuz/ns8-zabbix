# ns8-zabbix

This is the Zabbix monitoring system for [NethServer 8](https://github.com/NethServer/ns8-core).

## Install

Install via Software Center by adding my repo as explained [here](https://repo.mrmarkuz.com)

Install via CLI:

    add-module ghcr.io/nethserver/zabbix:0.0.0 

The output of the command will return the instance name.
Output example:

    {"module_id": "zabbix1", "image_name": "zabbix", "image_url": "ghcr.io/nethserver/zabbix:latest"}

## Configuration

Zabbix opens port 10051, so there can be just one instance per node.

The FQDN, the servername and the time zone needs to be configured.

The servername is shown under the Zabbix logo and in the page title (shown in browser tab).

The time zone is the PHP timezone format like "Europe/Vienna".

## Login

The default username is Admin and the password is zabbix. Please change the password as soon as possible.

## Allow connections to the MCP Server

The MCP server is reachable from `https://yourhost.domain.tld/mcp`.
Traefik acts as reverse proxy.
Use the zabbixX-mcp http route to restrict access.

To allow connections to the MCP server, edit the zabbix-mcp-server.env file...

```
runagent -m zabbix1 nano zabbix-mcp-server.env
```

...and add the following: (which allows all IPs)

```
ZBX_ALLOWEDIP=0.0.0.0/0
```

## Customization

### Zabbix server

The Zabbix server can be customized by adding environment variables to `zabbix-server.env`.

```
runagent -m zabbix1 nano zabbix-server.env
```

### Zabbix web

The Zabbix web server can be customized by adding environment variables to `zabbix-web.env`.

```
runagent -m zabbix1 nano zabbix-web.env
```

### Zabbix MCP server

The Zabbix MCP server can be customized by adding environment variables to `zabbix-mcp-server.env`.

```
runagent -m zabbix1 nano zabbix-mcp-server.env
```


### Zabbix agent

The Zabbix agent can be customized by adding environment variables to `zabbix-agent.env`...

```
runagent -m zabbix1 nano zabbix-web.env
```

...or by creating a custom conf file.

Enter zabbix environment:

```
runagent -m zabbix1
```

Create/edit custom conf file, in this example `override.conf`:

```
podman unshare nano $(podman volume inspect zabbix-agent-config --format={{.Mountpoint}})/override.conf
```

Zabbix needs to be restarted to apply the customizations.

## Add images to Zabbix

The images should be in png format. If an image already exists it won't be added.

Put the images to /home/zabbix1/.config/state/images, you need to create the directory images.

Enter the zabbix environment, in this example instance name zabbix1 is used.

    runagent -m zabbix1

Copy the images to the container:

    podman cp images postgresql-app:/var/lib/postgresql/data/

Import the images:

    podman exec -w /var/lib/postgresql/data -i postgresql-app bash -c "for d in images/*.png; do psql -U postgres -d zabbix -c \"insert into images (imageid,imagetype,name,image) values ((select max(imageid) +1 from images),1,'\$d',pg_read_binary_file('\$d'));\"; done"

The result are a lot of INSERT lines.

Remove the images from the container as they are already imported:

    podman exec -ti postgresql-app rm -rf /var/lib/postgresql/data/images

Exit the environment:

    exit

The images should be available in the web UI now.

## Import of NS7 Zabbix database (optional)

This is only possible before the web UI configuration of Zabbix.

Force a backup on NS7 by running `/etc/e-smith/events/actions/nethserver-zabbix-backup`
Copy `/var/lib/nethserver/zabbix/backup/zabbix.sql` from NS7 to the `/root` on NS8

Login to NS8 as root and run following commands. Define your zabbix instance in the first command, in this example it's zabbix1.

```
export instance=zabbix1 # Define the Zabbix instance name you want to import
sed -i -e 's/OWNER TO zabbix/OWNER TO postgres/g' zabbix.sql # Change user zabbix to postgres for NS8
runagent -m $instance mkdir restore # Create restore directory
cp zabbix.sql /home/$instance/.config/state/restore/ # Copy zabbix.sql to the created restore directory
chown $instance:$instance /home/$instance/.config/state/restore/zabbix.sql # Set right owner for zabbix.sql
runagent -m $instance # Go into the instance environment
# Run podman to import the DB
podman run \
    --cgroups=no-conmon \
    --replace -d --name postgresql-app \
    --volume postgres-data:/var/lib/postgresql/data:Z \
    --volume ./restore/:/docker-entrypoint-initdb.d/:Z \
    --env POSTGRES_USER=postgres \
    --env POSTGRES_PASSWORD=Nethesis,1234 \
    --env POSTGRES_DB=zabbix \
    --env TZ=UTC \
    ${POSTGRES_IMAGE}
```

Check logs if import is finished, following entry shows the end of the import:

`LOG: received fast shutdown request`

Execute following commands to tidy up:

```
podman stop postgresql-app # stop container
rm restore/zabbix.sql # remove zabbix.sql
exit # Exit zabbix environment
```

Now you can go on to module configuration in the web UI...

## Uninstall

To uninstall the instance via CLI:

    remove-module --no-preserve zabbix1
