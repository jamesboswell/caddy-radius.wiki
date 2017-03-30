# caddy-radius
Is a plugin for the [Caddy](https://caddyserver.com/) web server that enables HTTP Basic Authentication against RADIUS server(s).   [RADIUS](https://en.wikipedia.org/wiki/RADIUS) is a networking protocol that provides centralized authentication.  

By enabling Caddy to validate user credentials against a RADIUS server, a multitude of options in policy and authentication are available.  Depending on implementation the RADIUS server can check multiple different sources to authenticate users, such as internal, Active Directory, LDAP, Postgres, etc.   

