# caddy-radius
Is a plugin for the [Caddy](https://caddyserver.com/) web server that enables HTTP Basic Authentication against RADIUS server(s).   [RADIUS](https://en.wikipedia.org/wiki/RADIUS) is a networking protocol that provides centralized authentication.  

By enabling Caddy to validate user credentials against a RADIUS server, a multitude of options in policy and authentication are available.  Depending on implementation the RADIUS server can check one, or multiple different sources to authenticate users. Possible sources internal RADIUS configuration, Microsoft Active Directory, LDAP, Postgres, MySQL, etc.   

See a list of [RADIUS servers](https://github.com/jamesboswell/caddy-radius/wiki/RADIUS-Servers) here
