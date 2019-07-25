<div id="page" markdown="1">

<div id="main" class="aui-page-panel" markdown="1">

<div id="main-header" markdown="1">

<div id="breadcrumb-section" markdown="1">

1.  [Arnel Galorio](index.html)

</div>

<span id="title-text"> Arnel Galorio : Setting up Geneos Integrations using Docker \[WIP\] </span> [title-heading]
==================================================================================================

</div>

<div id="content" class="view" markdown="1">

<div class="page-metadata" markdown="1">

Created by <span class="author"> Arnel Galorio</span>, last modified on
Jul 25, 2019

</div>

<div id="main-content" class="wiki-content group" markdown="1">

Many of the 3rd party solutions that Geneos has an available integration
can be deployed via Docker. In this series of pages we will tackle how
to install Docker, deploy 3rd party docker images, and how connect to
those solutions via Geneos.

#### Docker Installation: [SettingupGeneosIntegrationsusingDocker[WIP]-DockerInstallation:]

<div class="table-wrap" markdown="1">

<table>
<tbody>
<tr class="odd">
<td style="text-align: center;">Commands &amp; Instructions</td>
<td style="text-align: center;">Expected Output</td>
</tr>
<tr class="even">
<td style="text-align: center;"><div class="content-wrapper">
<p><span style="color: rgb(50,50,50);">Run this command. It will add the official Docker repository, download the latest version of Docker, and install it:</span></p>
<div class="code panel pdl" style="border-width: 1px;">
<div class="codeContent panelContent pdl">
<pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: bash; gutter: false; theme: RDark" data-theme="RDark"><code>curl -fsSL https://get.docker.com/ | sh</code></pre>
</div>
</div>
<p>Expected output:</p>
<div class="code panel pdl" style="border-width: 1px;">
<div class="codeHeader panelHeader pdl hide-border-bottom">
<strong></strong> <span class="collapse-source expand-control" style="display:none;"><span class="expand-control-icon icon"> </span><span class="expand-control-text">Expand source</span></span> <span class="collapse-spinner-wrapper"></span>
</div>
<div class="codeContent panelContent pdl hide-toolbar">
<pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: bash; gutter: false; theme: RDark; collapse: true" data-theme="RDark"><code>[root@localhost ~]# curl -fsSL https://get.docker.com/ | sh
# Executing docker install script, commit: 6bf300318ebaab958c4adc341a8c7bb9f3a54a1a
+ sh -c &#39;yum install -y -q yum-utils&#39;
+ sh -c &#39;yum-config-manager --add-repo https://download.docker.com/linux/centos/docker-ce.repo&#39;
Loaded plugins: fastestmirror
adding repo from: https://download.docker.com/linux/centos/docker-ce.repo
grabbing file https://download.docker.com/linux/centos/docker-ce.repo to /etc/yum.repos.d/docker-ce.repo
repo saved to /etc/yum.repos.d/docker-ce.repo
+ &#39;[&#39; stable &#39;!=&#39; stable &#39;]&#39;
+ sh -c &#39;yum makecache&#39;
Loaded plugins: fastestmirror
Loading mirror speeds from cached hostfile
 * base: mirror.xtom.com.hk
 * extras: mirror.vpshosting.com.hk
 * updates: mirror.xtom.com.hk
base                                                                                                                                  | 3.6 kB  00:00:00
docker-ce-stable                                                                                                                      | 3.5 kB  00:00:00
extras                                                                                                                                | 3.4 kB  00:00:00
op5-epel                                                                                                                              | 5.4 kB  00:00:00
op5-monitor-updates                                                                                                                   | 3.6 kB  00:00:00
updates                                                                                                                               | 3.4 kB  00:00:00
(1/18): docker-ce-stable/x86_64/updateinfo                                                                                            |   55 B  00:00:00
(2/18): docker-ce-stable/x86_64/filelists_db                                                                                          |  15 kB  00:00:00
(3/18): docker-ce-stable/x86_64/primary_db                                                                                            |  31 kB  00:00:00
(4/18): base/7/x86_64/other_db                                                                                                        | 2.6 MB  00:00:01
(5/18): base/7/x86_64/filelists_db                                                                                                    | 7.1 MB  00:00:01
(6/18): docker-ce-stable/x86_64/other_db                                                                                              | 112 kB  00:00:00
(7/18): extras/7/x86_64/prestodelta                                                                                                   |  65 kB  00:00:00
(8/18): op5-epel/x86_64/prestodelta                                                                                                   | 2.2 kB  00:00:00
(9/18): extras/7/x86_64/filelists_db                                                                                                  | 246 kB  00:00:02
(10/18): extras/7/x86_64/other_db                                                                                                     | 127 kB  00:00:01
(11/18): op5-epel/x86_64/other_db                                                                                                     | 3.2 MB  00:00:02
(12/18): op5-monitor-updates/7/x86_64/other_db                                                                                        | 148 kB  00:00:01
(13/18): updates/7/x86_64/filelists_db                                                                                                | 4.6 MB  00:00:01
(14/18): updates/7/x86_64/other_db                                                                                                    | 659 kB  00:00:00
(15/18): updates/7/x86_64/prestodelta                                                                                                 | 829 kB  00:00:00
(16/18): op5-epel/x86_64/updateinfo_zck                                                                                               | 1.4 MB  00:00:08
(17/18): op5-monitor-updates/7/x86_64/filelists_db                                                                                    | 2.4 MB  00:00:09
(18/18): op5-epel/x86_64/filelists_db                                                                                                 |  12 MB  00:00:14
Metadata Cache Created
+ &#39;[&#39; -n &#39;&#39; &#39;]&#39;
+ sh -c &#39;yum install -y -q docker-ce&#39;
Delta RPMs disabled because /usr/bin/applydeltarpm not installed.
warning: /var/cache/yum/x86_64/7/docker-ce-stable/packages/containerd.io-1.2.6-3.3.el7.x86_64.rpm: Header V4 RSA/SHA512 Signature, key ID 621e9f35: NOKEY
Public key for containerd.io-1.2.6-3.3.el7.x86_64.rpm is not installed
Importing GPG key 0x621E9F35:
 Userid     : &quot;Docker Release (CE rpm) &lt;docker@docker.com&gt;&quot;
 Fingerprint: 060a 61c5 1b55 8a7f 742b 77aa c52f eb6b 621e 9f35
 From       : https://download.docker.com/linux/centos/gpg
setsebool:  SELinux is disabled.
If you would like to use Docker as a non-root user, you should now consider
adding your user to the &quot;docker&quot; group with something like:

  sudo usermod -aG docker your-user

Remember that you will have to log out and back in for this to take effect!

WARNING: Adding a user to the &quot;docker&quot; group will grant the ability to run
         containers which can be used to obtain root privileges on the
         docker host.
         Refer to https://docs.docker.com/engine/security/security/#docker-daemon-attack-surface
         for more information.
[root@localhost ~]# </code></pre>
</div>
</div>
</div></td>
<td style="text-align: center;"><div class="content-wrapper">

</div></td>
</tr>
<tr class="odd">
<td style="text-align: center;"><div class="content-wrapper">
<p><span style="color: rgb(50,50,50);">After installation has completed, start the Docker daemon:</span></p>
<div class="code panel pdl" style="border-width: 1px;">
<div class="codeContent panelContent pdl">
<pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: bash; gutter: false; theme: RDark" data-theme="RDark"><code>sudo systemctl start docker</code></pre>
</div>
</div>
</div></td>
<td style="text-align: center;"><div class="content-wrapper">
<div class="code panel pdl" style="border-width: 1px;">
<div class="codeHeader panelHeader pdl hide-border-bottom">
<strong></strong> <span class="collapse-source expand-control" style="display:none;"><span class="expand-control-icon icon"> </span><span class="expand-control-text">Expand source</span></span> <span class="collapse-spinner-wrapper"></span>
</div>
<div class="codeContent panelContent pdl hide-toolbar">
<pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: bash; gutter: false; theme: RDark; collapse: true" data-theme="RDark"><code>[root@localhost ~]# sudo systemctl start docker
[root@localhost ~]#</code></pre>
</div>
</div>
</div></td>
</tr>
<tr class="even">
<td style="text-align: center;"><div class="content-wrapper">
<p><span style="color: rgb(50,50,50);"><span style="color: rgb(50,50,50);">Lastly, make sure it starts at every server reboot:</span></span></p>
<div class="code panel pdl" style="border-width: 1px;">
<div class="codeContent panelContent pdl">
<pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: bash; gutter: false; theme: RDark" data-theme="RDark"><code>sudo systemctl enable docker</code></pre>
</div>
</div>
</div></td>
<td style="text-align: center;"><div class="content-wrapper">
<div class="code panel pdl" style="border-width: 1px;">
<div class="codeHeader panelHeader pdl hide-border-bottom">
<strong></strong> <span class="collapse-source expand-control" style="display:none;"><span class="expand-control-icon icon"> </span><span class="expand-control-text">Expand source</span></span> <span class="collapse-spinner-wrapper"></span>
</div>
<div class="codeContent panelContent pdl hide-toolbar">
<pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: bash; gutter: false; theme: RDark; collapse: true" data-theme="RDark"><code>[root@localhost ~]# sudo systemctl enable docker
Created symlink from /etc/systemd/system/multi-user.target.wants/docker.service to /usr/lib/systemd/system/docker.service.
[root@localhost ~]#</code></pre>
</div>
</div>
</div></td>
</tr>
<tr class="odd">
<td style="text-align: center;"><div class="content-wrapper">
<p>Verify that it's running:</p>
<div class="code panel pdl" style="border-width: 1px;">
<div class="codeContent panelContent pdl">
<pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: bash; gutter: false; theme: RDark" data-theme="RDark"><code>sudo systemctl status docker</code></pre>
</div>
</div>
</div></td>
<td style="text-align: center;"><div class="content-wrapper">
<div class="code panel pdl" style="border-width: 1px;">
<div class="codeHeader panelHeader pdl hide-border-bottom">
<strong></strong> <span class="collapse-source expand-control" style="display:none;"><span class="expand-control-icon icon"> </span><span class="expand-control-text">Expand source</span></span> <span class="collapse-spinner-wrapper"></span>
</div>
<div class="codeContent panelContent pdl hide-toolbar">
<pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: bash; gutter: false; theme: RDark; collapse: true" data-theme="RDark"><code>[root@localhost ~]# sudo systemctl status docker
● docker.service - Docker Application Container Engine
   Loaded: loaded (/usr/lib/systemd/system/docker.service; enabled; vendor preset: disabled)
   Active: active (running) since Wed 2019-07-24 13:05:47 +08; 2min 0s ago
     Docs: https://docs.docker.com
 Main PID: 4959 (dockerd)
   CGroup: /system.slice/docker.service
           └─4959 /usr/bin/dockerd -H fd:// --containerd=/run/containerd/containerd.sock

Jul 24 13:05:46 localhost.localdomain dockerd[4959]: time=&quot;2019-07-24T13:05:46.375054179+08:00&quot; level=info msg=&quot;ClientConn switching balancer to \...ule=grpc
Jul 24 13:05:46 localhost.localdomain dockerd[4959]: time=&quot;2019-07-24T13:05:46.375134178+08:00&quot; level=info msg=&quot;pickfirstBalancer: HandleSubConnSt...ule=grpc
Jul 24 13:05:46 localhost.localdomain dockerd[4959]: time=&quot;2019-07-24T13:05:46.375444887+08:00&quot; level=info msg=&quot;pickfirstBalancer: HandleSubConnSt...ule=grpc
Jul 24 13:05:46 localhost.localdomain dockerd[4959]: time=&quot;2019-07-24T13:05:46.439566995+08:00&quot; level=info msg=&quot;Loading containers: start.&quot;
Jul 24 13:05:47 localhost.localdomain dockerd[4959]: time=&quot;2019-07-24T13:05:47.051266932+08:00&quot; level=info msg=&quot;Default bridge (docker0) is assign...address&quot;
Jul 24 13:05:47 localhost.localdomain dockerd[4959]: time=&quot;2019-07-24T13:05:47.404380468+08:00&quot; level=info msg=&quot;Loading containers: done.&quot;
Jul 24 13:05:47 localhost.localdomain dockerd[4959]: time=&quot;2019-07-24T13:05:47.466765029+08:00&quot; level=info msg=&quot;Docker daemon&quot; commit=aeac9490dc g...=19.03.0
Jul 24 13:05:47 localhost.localdomain dockerd[4959]: time=&quot;2019-07-24T13:05:47.466852570+08:00&quot; level=info msg=&quot;Daemon has completed initialization&quot;
Jul 24 13:05:47 localhost.localdomain systemd[1]: Started Docker Application Container Engine.
Jul 24 13:05:47 localhost.localdomain dockerd[4959]: time=&quot;2019-07-24T13:05:47.519939076+08:00&quot; level=info msg=&quot;API listen on /var/run/docker.sock&quot;
Hint: Some lines were ellipsized, use -l to show in full.
[root@localhost ~]#</code></pre>
</div>
</div>
</div></td>
</tr>
<tr class="even">
<td style="text-align: center;"><div class="content-wrapper">
<p><span style="color: rgb(50,50,50);">If you want to avoid typing<span> </span></span><code>sudo</code><span style="color: rgb(50,50,50);"><span> </span>whenever you run the<span> </span></span><code>docker</code><span style="color: rgb(50,50,50);"><span> </span>command, add your username to the docker group:</span></p>
<div class="code panel pdl" style="border-width: 1px;">
<div class="codeContent panelContent pdl">
<pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: bash; gutter: false; theme: RDark" data-theme="RDark"><code>sudo usermod -aG docker $(whoami)</code></pre>
</div>
</div>
<p><em><span style="color: rgb(50,50,50);">note: You will need to log out of the Droplet and back in as the same user to enable this change.</span></em></p>
</div></td>
<td style="text-align: center;"><div class="content-wrapper">
<div class="code panel pdl" style="border-width: 1px;">
<div class="codeHeader panelHeader pdl hide-border-bottom">
<strong></strong> <span class="collapse-source expand-control" style="display:none;"><span class="expand-control-icon icon"> </span><span class="expand-control-text">Expand source</span></span> <span class="collapse-spinner-wrapper"></span>
</div>
<div class="codeContent panelContent pdl hide-toolbar">
<pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: bash; gutter: false; theme: RDark; collapse: true" data-theme="RDark"><code>[root@localhost ~]# sudo usermod -aG docker $(whoami)
[root@localhost ~]#</code></pre>
</div>
</div>
</div></td>
</tr>
<tr class="odd">
<td style="text-align: center;"><div class="content-wrapper">
<p><span style="color: rgb(50,50,50);">To view all available subcommands, type</span></p>
<div class="code panel pdl" style="border-width: 1px;">
<div class="codeContent panelContent pdl">
<pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: bash; gutter: false; theme: RDark" data-theme="RDark"><code>docker</code></pre>
</div>
</div>
</div></td>
<td style="text-align: center;"><div class="content-wrapper">
<div class="code panel pdl" style="border-width: 1px;">
<div class="codeHeader panelHeader pdl hide-border-bottom">
<strong></strong> <span class="collapse-source expand-control" style="display:none;"><span class="expand-control-icon icon"> </span><span class="expand-control-text">Expand source</span></span> <span class="collapse-spinner-wrapper"></span>
</div>
<div class="codeContent panelContent pdl hide-toolbar">
<pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: bash; gutter: false; theme: RDark; collapse: true" data-theme="RDark"><code>[root@localhost ~]# docker

Usage:  docker [OPTIONS] COMMAND

A self-sufficient runtime for containers

Options:
      --config string      Location of client config files (default &quot;/root/.docker&quot;)
  -c, --context string     Name of the context to use to connect to the daemon (overrides DOCKER_HOST env var and default context set with &quot;docker
                           context use&quot;)
  -D, --debug              Enable debug mode
  -H, --host list          Daemon socket(s) to connect to
  -l, --log-level string   Set the logging level (&quot;debug&quot;|&quot;info&quot;|&quot;warn&quot;|&quot;error&quot;|&quot;fatal&quot;) (default &quot;info&quot;)
      --tls                Use TLS; implied by --tlsverify
      --tlscacert string   Trust certs signed only by this CA (default &quot;/root/.docker/ca.pem&quot;)
      --tlscert string     Path to TLS certificate file (default &quot;/root/.docker/cert.pem&quot;)
      --tlskey string      Path to TLS key file (default &quot;/root/.docker/key.pem&quot;)
      --tlsverify          Use TLS and verify the remote
  -v, --version            Print version information and quit

Management Commands:
  builder     Manage builds
  config      Manage Docker configs
  container   Manage containers
  context     Manage contexts
  engine      Manage the docker engine
  image       Manage images
  network     Manage networks
  node        Manage Swarm nodes
  plugin      Manage plugins
  secret      Manage Docker secrets
  service     Manage services
  stack       Manage Docker stacks
  swarm       Manage Swarm
  system      Manage Docker
  trust       Manage trust on Docker images
  volume      Manage volumes

Commands:
  attach      Attach local standard input, output, and error streams to a running container
  build       Build an image from a Dockerfile
  commit      Create a new image from a container&#39;s changes
  cp          Copy files/folders between a container and the local filesystem
  create      Create a new container
  diff        Inspect changes to files or directories on a container&#39;s filesystem
  events      Get real time events from the server
  exec        Run a command in a running container
  export      Export a container&#39;s filesystem as a tar archive
  history     Show the history of an image
  images      List images
  import      Import the contents from a tarball to create a filesystem image
  info        Display system-wide information
  inspect     Return low-level information on Docker objects
  kill        Kill one or more running containers
  load        Load an image from a tar archive or STDIN
  login       Log in to a Docker registry
  logout      Log out from a Docker registry
  logs        Fetch the logs of a container
  pause       Pause all processes within one or more containers
  port        List port mappings or a specific mapping for the container
  ps          List containers
  pull        Pull an image or a repository from a registry
  push        Push an image or a repository to a registry
  rename      Rename a container
  restart     Restart one or more containers
  rm          Remove one or more containers
  rmi         Remove one or more images
  run         Run a command in a new container
  save        Save one or more images to a tar archive (streamed to STDOUT by default)
  search      Search the Docker Hub for images
  start       Start one or more stopped containers
  stats       Display a live stream of container(s) resource usage statistics
  stop        Stop one or more running containers
  tag         Create a tag TARGET_IMAGE that refers to SOURCE_IMAGE
  top         Display the running processes of a container
  unpause     Unpause all processes within one or more containers
  update      Update configuration of one or more containers
  version     Show the Docker version information
  wait        Block until one or more containers stop, then print their exit codes

Run &#39;docker COMMAND --help&#39; for more information on a command.
[root@localhost ~]#</code></pre>
</div>
</div>
</div></td>
</tr>
<tr class="even">
<td style="text-align: center;"><div class="content-wrapper">
<p>To view system-wide information, use:</p>
<div class="code panel pdl" style="border-width: 1px;">
<div class="codeContent panelContent pdl">
<pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: bash; gutter: false; theme: RDark" data-theme="RDark"><code>docker info</code></pre>
</div>
</div>
</div></td>
<td style="text-align: center;"><div class="content-wrapper">
<div class="code panel pdl" style="border-width: 1px;">
<div class="codeHeader panelHeader pdl hide-border-bottom">
<strong></strong> <span class="collapse-source expand-control" style="display:none;"><span class="expand-control-icon icon"> </span><span class="expand-control-text">Expand source</span></span> <span class="collapse-spinner-wrapper"></span>
</div>
<div class="codeContent panelContent pdl hide-toolbar">
<pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: bash; gutter: false; theme: RDark; collapse: true" data-theme="RDark"><code>[root@localhost ~]# docker info
Client:
 Debug Mode: false

Server:
 Containers: 0
  Running: 0
  Paused: 0
  Stopped: 0
 Images: 0
 Server Version: 19.03.0
 Storage Driver: overlay2
  Backing Filesystem: xfs
  Supports d_type: true
  Native Overlay Diff: true
 Logging Driver: json-file
 Cgroup Driver: cgroupfs
 Plugins:
  Volume: local
  Network: bridge host ipvlan macvlan null overlay
  Log: awslogs fluentd gcplogs gelf journald json-file local logentries splunk syslog
 Swarm: inactive
 Runtimes: runc
 Default Runtime: runc
 Init Binary: docker-init
 containerd version: 894b81a4b802e4eb2a91d1ce216b8817763c29fb
 runc version: 425e105d5a03fabd737a126ad93d62a9eeede87f
 init version: fec3683
 Security Options:
  seccomp
   Profile: default
 Kernel Version: 3.10.0-957.el7.x86_64
 Operating System: CentOS Linux 7 (Core)
 OSType: linux
 Architecture: x86_64
 CPUs: 1
 Total Memory: 1.795GiB
 Name: localhost.localdomain
 ID: 622U:7DVK:MZZS:3L2N:RVFC:5PFJ:XZW2:4RA3:FPB7:RTJY:GPSL:FL72
 Docker Root Dir: /var/lib/docker
 Debug Mode: false
 Registry: https://index.docker.io/v1/
 Labels:
 Experimental: false
 Insecure Registries:
  127.0.0.0/8
 Live Restore Enabled: false

[root@localhost ~]#</code></pre>
</div>
</div>
</div></td>
</tr>
<tr class="odd">
<td style="text-align: center;"><div class="content-wrapper">
<p><span style="color: rgb(50,50,50);">To check whether you can access and download images from Docker Hub, type:</span></p>
<div class="code panel pdl" style="border-width: 1px;">
<div class="codeContent panelContent pdl">
<pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: bash; gutter: false; theme: RDark" data-theme="RDark"><code>docker run hello-world</code></pre>
</div>
</div>
</div></td>
<td style="text-align: center;"><div class="content-wrapper">
<div class="code panel pdl" style="border-width: 1px;">
<div class="codeHeader panelHeader pdl hide-border-bottom">
<strong></strong> <span class="collapse-source expand-control" style="display:none;"><span class="expand-control-icon icon"> </span><span class="expand-control-text">Expand source</span></span> <span class="collapse-spinner-wrapper"></span>
</div>
<div class="codeContent panelContent pdl hide-toolbar">
<pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: bash; gutter: false; theme: RDark; collapse: true" data-theme="RDark"><code>[root@localhost ~]# sudo usermod -aG docker $(whoami)
[root@localhost ~]#</code></pre>
</div>
</div>
</div></td>
</tr>
<tr class="even">
<td style="text-align: center;"><div class="content-wrapper">
<p><span style="color: rgb(50,50,50);">You can search for images available on Docker Hub by using the<span> </span></span><code>docker</code><span style="color: rgb(50,50,50);"><span> </span>command with the<span> </span></span><code>search</code><span style="color: rgb(50,50,50);"><span> </span>subcommand.</span></p>
<div class="code panel pdl" style="border-width: 1px;">
<div class="codeContent panelContent pdl">
<pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: bash; gutter: false; theme: RDark" data-theme="RDark"><code>docker search mariadb</code></pre>
</div>
</div>
</div></td>
<td style="text-align: center;"><div class="content-wrapper">
<div class="code panel pdl" style="border-width: 1px;">
<div class="codeHeader panelHeader pdl hide-border-bottom">
<strong></strong> <span class="collapse-source expand-control" style="display:none;"><span class="expand-control-icon icon"> </span><span class="expand-control-text">Expand source</span></span> <span class="collapse-spinner-wrapper"></span>
</div>
<div class="codeContent panelContent pdl hide-toolbar">
<pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: bash; gutter: false; theme: RDark; collapse: true" data-theme="RDark"><code>[root@localhost ~]# sudo usermod -aG docker $(whoami)
[root@localhost ~]#</code></pre>
</div>
</div>
</div></td>
</tr>
<tr class="odd">
<td style="text-align: center;"><div class="content-wrapper">
<p><span style="color: rgb(50,50,50);">You can download it to your computer using the<span> </span></span><code>pull</code><span style="color: rgb(50,50,50);"><span> </span>subcommand, like so:</span></p>
<div class="code panel pdl" style="border-width: 1px;">
<div class="codeContent panelContent pdl">
<pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: bash; gutter: false; theme: RDark" data-theme="RDark"><code>docker pull mongo</code></pre>
</div>
</div>
</div></td>
<td style="text-align: center;"><div class="content-wrapper">
<div class="code panel pdl" style="border-width: 1px;">
<div class="codeHeader panelHeader pdl hide-border-bottom">
<strong></strong> <span class="collapse-source expand-control" style="display:none;"><span class="expand-control-icon icon"> </span><span class="expand-control-text">Expand source</span></span> <span class="collapse-spinner-wrapper"></span>
</div>
<div class="codeContent panelContent pdl hide-toolbar">
<pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: bash; gutter: false; theme: RDark; collapse: true" data-theme="RDark"><code>[root@localhost ~]# sudo usermod -aG docker $(whoami)
[root@localhost ~]#</code></pre>
</div>
</div>
</div></td>
</tr>
<tr class="even">
<td style="text-align: center;"><div class="content-wrapper">
<div class="code panel pdl" style="border-width: 1px;">
<div class="codeContent panelContent pdl">
<pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: bash; gutter: false; theme: RDark" data-theme="RDark"><code>docker info</code></pre>
</div>
</div>
</div></td>
<td style="text-align: center;"><div class="content-wrapper">
<div class="code panel pdl" style="border-width: 1px;">
<div class="codeHeader panelHeader pdl hide-border-bottom">
<strong></strong> <span class="collapse-source expand-control" style="display:none;"><span class="expand-control-icon icon"> </span><span class="expand-control-text">Expand source</span></span> <span class="collapse-spinner-wrapper"></span>
</div>
<div class="codeContent panelContent pdl hide-toolbar">
<pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: bash; gutter: false; theme: RDark; collapse: true" data-theme="RDark"><code>[root@localhost ~]# sudo usermod -aG docker $(whoami)
[root@localhost ~]#</code></pre>
</div>
</div>
</div></td>
</tr>
<tr class="odd">
<td style="text-align: center;"><div class="content-wrapper">
<div class="code panel pdl" style="border-width: 1px;">
<div class="codeContent panelContent pdl">
<pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: bash; gutter: false; theme: RDark" data-theme="RDark"><code>docker info</code></pre>
</div>
</div>
</div></td>
<td style="text-align: center;"><div class="content-wrapper">
<div class="code panel pdl" style="border-width: 1px;">
<div class="codeHeader panelHeader pdl hide-border-bottom">
<strong></strong> <span class="collapse-source expand-control" style="display:none;"><span class="expand-control-icon icon"> </span><span class="expand-control-text">Expand source</span></span> <span class="collapse-spinner-wrapper"></span>
</div>
<div class="codeContent panelContent pdl hide-toolbar">
<pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: bash; gutter: false; theme: RDark; collapse: true" data-theme="RDark"><code>[root@localhost ~]# sudo usermod -aG docker $(whoami)
[root@localhost ~]#</code></pre>
</div>
</div>
</div></td>
</tr>
<tr class="even">
<td style="text-align: center;"><div class="content-wrapper">
<div class="code panel pdl" style="border-width: 1px;">
<div class="codeContent panelContent pdl">
<pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: bash; gutter: false; theme: RDark" data-theme="RDark"><code>docker info</code></pre>
</div>
</div>
<div class="code panel pdl" style="border-width: 1px;">
<div class="codeContent panelContent pdl">
<pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: bash; gutter: false; theme: RDark" data-theme="RDark"><code>docker info</code></pre>
</div>
</div>
</div></td>
<td style="text-align: center;"><br />
</td>
</tr>
<tr class="odd">
<td style="text-align: center;"><div class="content-wrapper">
<div class="code panel pdl" style="border-width: 1px;">
<div class="codeContent panelContent pdl">
<pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: bash; gutter: false; theme: RDark" data-theme="RDark"><code>docker info</code></pre>
</div>
</div>
</div></td>
<td style="text-align: center;"><br />
</td>
</tr>
<tr class="even">
<td style="text-align: center;"><div class="content-wrapper">
<div class="code panel pdl" style="border-width: 1px;">
<div class="codeContent panelContent pdl">
<pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: bash; gutter: false; theme: RDark" data-theme="RDark"><code>docker info</code></pre>
</div>
</div>
</div></td>
<td style="text-align: center;"><br />
</td>
</tr>
</tbody>
</table>

</div>

``` code-pre
```

docker run -d -p 27017-27019:27017-27019 --name mongodb\_3\_6\_0
mongo:3.6.0

  

docker exec -it mongodb\_3\_6\_0 bash

  

  

monggo client

  

rpm -ivh
<a href="https://repo.mongodb.org/yum/redhat/6Server/mongodb-org/3.6/x86_64/RPMS/mongodb-org-shell-3.6.0-1.el6.x86_64.rpm" class="external-link">https://repo.mongodb.org/yum/redhat/6Server/mongodb-org/3.6/x86_64/RPMS/mongodb-org-shell-3.6.0-1.el6.x86_64.rpm</a>

</div>

</div>

</div>

<div id="footer" markdown="1" role="contentinfo">

<div class="section footer-body" markdown="1">

Document generated by Confluence on Jul 25, 2019 01:55

<div id="footer-logo" markdown="1">

[Atlassian](http://www.atlassian.com/)

</div>

</div>

</div>

</div>
