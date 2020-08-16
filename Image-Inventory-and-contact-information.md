The following table contains a list of docker images used by various components, their slack handle and github repo. The purpose of this table is to help cf-for-k8s team members to reach out the right slack channel/repo on questions related to image annotations, image ownership etc.

|  **IMAGE** | **OWNER** | **CONTACT INFO** | **REPO** |
| --- | --- | --- | --- |
|   |  |  |  |
|  cloudfoundry/capi-kpack-watcher | CF | slack:cloudfoundry#capi | https://github.com/cloudfoundry/capi-k8s-release/tree/master/src/cf-api-controllers |
|  cloudfoundry/capi-nginx | CF | slack:cloudfoundry#capi | https://github.com/cloudfoundry/capi-k8s-release/blob/master/dockerfiles/nginx/Dockerfile |
|  cloudfoundry/cloud-controller-ng | CF | slack:cloudfoundry#capi | https://github.com/cloudfoundry/cloud_controller_ng |
|  eirini/recipe-downloader | CF | slack:cloudfoundry#eirini-dev | https://github.com/cloudfoundry-incubator/eirini-release |
|  eirini/recipe-executor | CF | slack:cloudfoundry#eirini-dev | https://github.com/cloudfoundry-incubator/eirini-release |
|  eirini/recipe-uploader | CF | slack:cloudfoundry#eirini-dev | https://github.com/cloudfoundry-incubator/eirini-release |
|  gcr.io/cf-build-service-public/kpack/build-init | pivotal | slack:cloudfoundry#kpack | https://github.com/pivotal/kpack |
|  gcr.io/cf-build-service-public/kpack/completion | pivotal | slack:cloudfoundry#kpack | https://github.com/pivotal/kpack |
|  gcr.io/cf-build-service-public/kpack/controller | pivotal | slack:cloudfoundry#kpack | https://github.com/pivotal/kpack |
|  gcr.io/cf-build-service-public/kpack/lifecycle | pivotal | slack:cloudfoundry#kpack | https://github.com/pivotal/kpack |
|  gcr.io/cf-build-service-public/kpack/rebase | pivotal | slack:cloudfoundry#kpack | https://github.com/pivotal/kpack |
|  gcr.io/cf-build-service-public/kpack/webhook | pivotal | slack:cloudfoundry#kpack | https://github.com/pivotal/kpack |
|  gcr.io/cf-networking-images/cf-k8s-networking/routecontroller | CF | slack:cloudfoundry#networking | https://github.com/cloudfoundry/cf-k8s-networking/tree/develop/routecontroller |
|  gcr.io/cf-routing/pilot | CNCF | slack:cloudfoundry#networking |  |
|  gcr.io/cf-routing/proxyv2 | CNCF | slack:cloudfoundry#networking | proxyv2 is an Istio image running on ingress gateways and sidecars. It doesn’t have one repo source code, and it’s a mix of istio/istio, istio/proxy and istio/envoy (edited) |
|  gcr.io/paketo-buildpacks/build | CNCF | ? | ? |
|  gcr.io/paketo-buildpacks/dotnet-core | CNCF | slack:cloudfoundry#kpack | https://github.com/paketo-buildpacks |
|  gcr.io/paketo-buildpacks/go | CNCF | slack:cloudfoundry#kpack | https://github.com/paketo-buildpacks |
|  gcr.io/paketo-buildpacks/java | CNCF | slack:cloudfoundry#kpack | https://github.com/paketo-buildpacks |
|  gcr.io/paketo-buildpacks/nodejs | CNCF | slack:cloudfoundry#kpack | https://github.com/paketo-buildpacks |
|  gcr.io/paketo-buildpacks/php | CNCF | slack:cloudfoundry#kpack | https://github.com/paketo-buildpacks |
|  gcr.io/paketo-buildpacks/procfile | CNCF | slack:cloudfoundry#kpack | https://github.com/paketo-buildpacks |
|  gcr.io/paketo-buildpacks/run | CNCF | ? | ? |
|  gcr.io/paketo-community/python | ? | slack:cloudfoundry#kpack | https://github.com/paketo-community/python |
|  gcr.io/paketo-community/ruby | ? | slack:cloudfoundry#kpack | https://github.com/paketo-community/ruby |
|  index.docker.io/bitnami/postgresql | bitnami | https://community.bitnami.com/ | https://github.com/bitnami/bitnami-docker-postgresql |
|  index.docker.io/cfidentity/uaa | CF | slack:cloudfoundry#uaa | https://github.com/cloudfoundry/uaa |
|  index.docker.io/eirini/eirini-controller | CF | slack:cloudfoundry#eirini-dev | https://github.com/cloudfoundry-incubator/eirini |
|  index.docker.io/minio/minio | min.io | slack:MinIO | https://github.com/minio/minio |
|  index.docker.io/relintdockerhubpushbot/cf-for-k8s-eirini-event-reporter | CF | slack:cloudfoundry#eirini-dev | https://github.com/cloudfoundry-incubator/eirini-release |
|  index.docker.io/relintdockerhubpushbot/cf-for-k8s-eirini-opi | CF | slack:cloudfoundry#eirini-dev | https://github.com/cloudfoundry-incubator/eirini-release |
|  index.docker.io/relintdockerhubpushbot/cf-for-k8s-eirini-task-reporter | CF | slack:cloudfoundry#eirini-dev | https://github.com/cloudfoundry-incubator/eirini-release |
|  logcache/cf-k8s-logging | CF | slack:cloudfoundry#logging-and-metrics | https://github.com/cloudfoundry/cf-k8s-logging |
|  logcache/log-cache | CF | slack:cloudfoundry#logging-and-metrics | https://github.com/cloudfoundry/log-cache-release |
|  logcache/log-cache-cf-auth-proxy | CF | slack:cloudfoundry#logging-and-metrics | https://github.com/cloudfoundry/log-cache-release |
|  logcache/log-cache-gateway | CF | slack:cloudfoundry#logging-and-metrics | https://github.com/cloudfoundry/log-cache-release |
|  logcache/syslog-server | CF | slack:cloudfoundry#logging-and-metrics | https://github.com/cloudfoundry/log-cache-release |
|  oratos/metric-proxy | CF |  | https://github.com/cloudfoundry/metric-proxy ? |
|  oratos/statsd_exporter:v0.15.0 | prometheus.io | irc.freenode.net#prometheus | https://github.com/prometheus/statsd_exporter |