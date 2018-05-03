== Install Prebuild Package ==
* link: https://dist.ipfs.io/go-ipfs/v0.4.14/go-ipfs_v0.4.14_linux-amd64.tar.gz
* download Package
 1664  tar -xzvf go-ipfs_v0.4.14_linux-amd64.tar.gz 
 1665  cd go-ipfs/
 1666  ll
 1667  ./install.sh 
 1668  sudo ./install.sh 
 1669  ipfs help
 1670  history
* tonycai@dolphin:~/Downloads/go-ipfs$ ipfs help
<pre>
USAGE
  ipfs - Global p2p merkle-dag filesystem.

  ipfs [--config=<config> | -c] [--debug=<debug> | -D] [--help=<help>] [-h=<h>] [--local=<local> | -L] [--api=<api>] <command> ...

SUBCOMMANDS
  BASIC COMMANDS
    init          Initialize ipfs local configuration
    add <path>    Add a file to IPFS
    cat <ref>     Show IPFS object data
    get <ref>     Download IPFS objects
    ls <ref>      List links from an object
    refs <ref>    List hashes of links from an object
  
  DATA STRUCTURE COMMANDS
    block         Interact with raw blocks in the datastore
    object        Interact with raw dag nodes
    files         Interact with objects as if they were a unix filesystem
    dag           Interact with IPLD documents (experimental)
  
  ADVANCED COMMANDS
    daemon        Start a long-running daemon process
    mount         Mount an IPFS read-only mountpoint
    resolve       Resolve any type of name
    name          Publish and resolve IPNS names
    key           Create and list IPNS name keypairs
    dns           Resolve DNS links
    pin           Pin objects to local storage
    repo          Manipulate the IPFS repository
    stats         Various operational stats
    p2p           Libp2p stream mounting
    filestore     Manage the filestore (experimental)
  
  NETWORK COMMANDS
    id            Show info about IPFS peers
    bootstrap     Add or remove bootstrap peers
    swarm         Manage connections to the p2p network
    dht           Query the DHT for values or peers
    ping          Measure the latency of a connection
    diag          Print diagnostics
  
  TOOL COMMANDS
    config        Manage configuration
    version       Show ipfs version information
    update        Download and apply go-ipfs updates
    commands      List all available commands
  
  Use 'ipfs <command> --help' to learn more about each command.
  
  ipfs uses a repository in the local file system. By default, the repo is
  located at ~/.ipfs. To change the repo location, set the $IPFS_PATH
  environment variable:
  
    export IPFS_PATH=/path/to/ipfsrepo
  
  EXIT STATUS
  
  The CLI will exit with one of the following values:
  
  0     Successful execution.
  1     Failed executions.
</pre>

== init repos ==
<pre>
tonycai@dolphin:~/workspace/ipfs$ ipfs init
initializing IPFS node at /home/tonycai/.ipfs
generating 2048-bit RSA keypair...done
peer identity: QmeQHbW6fP3Tq9AE88RPRJFd54ZBvqokS4g9R1CQpRoSFo
to get started, enter:

	ipfs cat /ipfs/QmS4ustL54uo8FzR9455qaxZwuMiUhyvMcX9Ba8nUH4uVv/readme
</pre>
== Readme MD==
<pre>
tonycai@dolphin:~/workspace/ipfs$ ipfs cat /ipfs/QmS4ustL54uo8FzR9455qaxZwuMiUhyvMcX9Ba8nUH4uVv/readme
Hello and Welcome to IPFS!

██╗██████╗ ███████╗███████╗
██║██╔══██╗██╔════╝██╔════╝
██║██████╔╝█████╗  ███████╗
██║██╔═══╝ ██╔══╝  ╚════██║
██║██║     ██║     ███████║
╚═╝╚═╝     ╚═╝     ╚══════╝

If you're seeing this, you have successfully installed
IPFS and are now interfacing with the ipfs merkledag!

 -------------------------------------------------------
| Warning:                                              |
|   This is alpha software. Use at your own discretion! |
|   Much is missing or lacking polish. There are bugs.  |
|   Not yet secure. Read the security notes for more.   |
 -------------------------------------------------------

Check out some of the other files in this directory:

  ./about
  ./help
  ./quick-start     <-- usage examples
  ./readme          <-- this file
  ./security-notes
</pre>

==Modify Storage Space Limit==
<pre>
tonycai@dolphin:~/.ipfs$ export EDITOR=/usr/bin/vim
tonycai@dolphin:~/.ipfs$ vi ~/.bashrc 
tonycai@dolphin:~/.ipfs$ ipfs config edit
</pre>

== view ipfs node info ==
<pre>
tonycai@dolphin:~$ ipfs id
{
	"ID": "QmeQHbW6fP3Tq9AE88RPRJFd54ZBvqokS4g9R1CQpRoSFo",
	"PublicKey": "CAASpgIwggEiMA0GCSqGSIb3DQEBAQUAA4IBDwAwggEKAoIBAQC5KMM4ufEtoqdVT0v47uxsipctYXno6/QJcFN1auWBEFLMAy6XD5B7NhYapPPFsncxmgvVpIIA2WoEbfr7in7AbMXx0NTOnU+Lrdc4xGtJ8xzrg0Rs0mm3l299zhw7ibcVPqbBK5a5vBZvbXM1uw8VoOrTMw/hpwdOnPGj3RjoEd+cJqL0/zmNP5y5y242hAJb8ZyepRAZIUr01DWHxzLFIDPHJ1Vrm776AHHQhXQwMwzWEhJi67Jhfo8mn3gCpTtMkSeq6E5Dk2/BYz1DQ9Syvz/LLC4DIZIQpzzeOYhdzyacGLto6KF2MHMt9xeibSLatwahQEsBj3lrar0qydy1AgMBAAE=",
	"Addresses": null,
	"AgentVersion": "go-ipfs/0.4.14/",
	"ProtocolVersion": "ipfs/0.1.0"
}

</pre>
== startup ipfs node ==
<pre>
tonycai@dolphin:~/.ipfs$ ipfs daemon
Initializing daemon...
Successfully raised file descriptor limit to 2048.
Swarm listening on /ip4/10.196.35.242/tcp/4001
Swarm listening on /ip4/127.0.0.1/tcp/4001
Swarm listening on /ip6/::1/tcp/4001
Swarm listening on /p2p-circuit/ipfs/QmeQHbW6fP3Tq9AE88RPRJFd54ZBvqokS4g9R1CQpRoSFo
Swarm announcing /ip4/10.196.35.242/tcp/4001
Swarm announcing /ip4/127.0.0.1/tcp/4001
Swarm announcing /ip6/::1/tcp/4001
API server listening on /ip4/127.0.0.1/tcp/5001
Gateway (readonly) server listening on /ip4/127.0.0.1/tcp/8080
Daemon is ready
</pre>
== to raising file descriptor limit ==
* ulimit, 释放一些限制
<pre>
/etc/security/limits.conf 增加* - nofile 65535
/etc/profile 增加 ulimit -HSn 65535
执行ulimit -HSn 65535
执行ulimit -n 确认
</pre>

==Web Interface==
* IPFS提供了一个友好的WEB访问接口，用户可通过 http://ipfs.io/hash

==References==
* [https://www.jianshu.com/p/dd5727130504?utm_campaign=maleskine&utm_content=note&utm_medium=pc_all_hots&utm_source=recommendation 安装配置IPFS]
