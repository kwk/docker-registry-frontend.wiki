The following nginx configurations will provide a proxy for both the registry, and this frontend-ui
These configurations expect that you're using DNS or a <code>--link </code> in your docker run to 
provide the correct names for your <code>upstream</code> statements.

This nginx configuration expects you to have DNS or /etc/hosts entries so that machines & users can access the registry at <code> https://privregistry.domain </code> and the frontendui at <code> https://registryui.domain</code>

The docker run statements provide the hostnames needed for the nginx config via the --link - this also allows you to not need a <code>-p 5000:5000</code> to expose your registry to host network ports. (or likewise, your registry-frontend docker container's Apache port) 

~~~
docker run  -e ENV -e ENV --name registry_frontend kwk/registry-frontend
docker run  [all your -e ENV=val to config registry] --name privregistry_registry shastafareye/docker-registry
docker run -v /some/dir/nginx:/etc/nginx --link registry_frontend:frontend --link privregistry_registry:registry shastafareye/nginx
```
Those are basic gists of the docker run lines needed to use the below nginx configurations.

etc/nginx/sites-enabled/registry-frontend.conf
```
# For versions of nginx > 1.3.9 that include chunked transfer encoding support
# Replace with appropriate values where necessary

upstream registry-frontend {
  server frontend:80;
}

# uncomment if you want a 301 redirect for users attempting to connect
# on port 80
# NOTE: docker client will still fail. This is just for convenience
# server {
#   listen *:80;
#   server_name my.docker.registry.com;
#   return 301 https://$server_name$request_uri;
# }

server {
  listen 443;
  server_name registryui.domain;

  ssl on;
  ssl_certificate /etc/ssl/certs/docker-registry;
  ssl_certificate_key /etc/ssl/private/docker-registry;

  client_max_body_size 0; # disable any limits to avoid HTTP 413 for large image uploads


  location / {
    include               /etc/nginx/conf.d/registry-frontend.conf;
  }
}
```
etc/nginx/conf.d/registry-frontend.conf
```
proxy_pass                       http://registry-frontend;
proxy_set_header  Host           $http_host;   # required for docker client's sake
proxy_set_header  X-Real-IP      $remote_addr; # pass on real client's IP
#proxy_set_header  Authorization  ""; # see https://github.com/dotcloud/docker-registry/issues/170
proxy_read_timeout               900;
```

etc/nginx/sites-enabled/privregistry.domain.conf
```
# For versions of nginx > 1.3.9 that include chunked transfer encoding support
# Replace with appropriate values where necessary

upstream docker-registry {
  server registry:5000;
}
# uncomment if you want a 301 redirect for users attempting to connect
# on port 80
# NOTE: docker client will still fail. This is just for convenience
# server {
#   listen *:80;
#   server_name my.docker.registry.com;
#   return 301 https://$server_name$request_uri;
# }

server {
  listen 443;
  server_name privregistry.domain;

  ssl on;
  ssl_certificate /etc/ssl/certs/docker-registry;
  ssl_certificate_key /etc/ssl/private/docker-registry;

  client_max_body_size 0; # disable any limits to avoid HTTP 413 for large image uploads

  # required to avoid HTTP 411: see Issue #1486 (https://github.com/docker/docker/issues/1486)
  chunked_transfer_encoding on;

  location / {
    auth_basic            "Restricted";
    auth_basic_user_file  /etc/nginx/docker-registry.htpasswd;
    include               /etc/nginx/conf.d/docker-registry.conf;
  }

  location /_ping {
    auth_basic off;
    include               /etc/nginx/conf.d/docker-registry.conf;
  }

  location /v1/_ping {
    auth_basic off;
    include               /etc/nginx/conf.d/docker-registry.conf;
  }
}
```

etc/nginx/conf.d/docker-registry.conf
```
proxy_pass                       http://docker-registry;
client_body_timeout		 30s;
client_body_in_single_buffer	 on;
client_body_temp_path 		 /dev/nginx 1 2;
client_max_body_size		 0;
chunked_transfer_encoding	 on;
tcp_nodelay			 on;
tcp_nopush			 off;
proxy_max_temp_file_size	 3172m;
sendfile_max_chunk		 0;
sendfile			 off;
proxy_set_header  Host           $http_host;   # required for docker client's sake
proxy_set_header  X-Real-IP      $remote_addr; # pass on real client's IP
proxy_set_header  Authorization  ""; # see https://github.com/dotcloud/docker-registry/issues/170
proxy_read_timeout               120s;
reset_timedout_connection 	 on;
```

