# OpenShift

# Introduction

## References

* https://docs.openshift.com/container-platform/3.11/architecture/networking/routes.html

# Troubleshooting

#### nginx: [warn] the "user" directive makes sense only if the master process runs with super-user privileges, ignored in /etc/nginx/nginx.conf:2
* https://webcache.googleusercontent.com/search?q=cache:GCFCZn8HkuoJ:https://torstenwalter.de/openshift/nginx/2017/08/04/nginx-on-openshift.html+&cd=5&hl=en&ct=clnk&gl=uk&client=firefox-b-d
  * https://www.google.com/url?sa=t&rct=j&q=&esrc=s&source=web&cd=1&cad=rja&uact=8&ved=2ahUKEwjb7PWCzu_gAhUhmYsKHR3MCfsQFjAAegQICRAB&url=https%3A%2F%2Ftorstenwalter.de%2Fopenshift%2Fnginx%2F2017%2F08%2F04%2Fnginx-on-openshift.html&usg=AOvVaw3wDgiEurhQp2XW8d483SAx

```
# users are not allowed to listen on priviliged ports
RUN sed -i.bak 's/listen\(.*\)80;/listen 8081;/' /etc/nginx/conf.d/default.conf
EXPOSE 8081
# comment user directive as master process is run as user in OpenShift anyhow
RUN sed -i.bak 's/^user/#user/' /etc/nginx/nginx.conf
```