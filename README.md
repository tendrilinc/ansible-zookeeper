ansible-zookeeper
=================

[![Build Status](https://travis-ci.org/AnsibleShipyard/ansible-zookeeper.svg?branch=master)](https://travis-ci.org/AnsibleShipyard/ansible-zookeeper)


## Usage

docker pull [ansibleshipyard/ansible-zookeeper](https://registry.hub.docker.com/u/ansibleshipyard/ansible-zookeeper/)


ZooKeeper playbook for Ansible

Support open source!

NOTE: This role requires java (8 or later) support or the following role defined:
  - ansible-java

## Security

The role installs ZooKeeper 3.8.0 or later (3.9.7 by default) and configures it so that:

- the client port binds only to `client_port_address` (default: the host's primary IPv4 address);
- every client session must authenticate with SASL (DIGEST-MD5) as a user in
  `zookeeper_sasl_users` (`{name: password}`); unauthenticated sessions are rejected.
  Java clients from ZooKeeper 3.9 on also need `-Dzookeeper.fips-mode=false` to use DIGEST-MD5;
- only the four-letter-word commands in `zookeeper_4lw_whitelist` (default `ruok,srvr`) are
  answered, and the AdminServer is disabled;
- when `zookeeper_hosts` has more than one entry, quorum and leader-election traffic uses mutual TLS.
  Set `zookeeper_quorum_tls_cert`, `zookeeper_quorum_tls_key` (PEM) and `zookeeper_quorum_tls_ca`
  (PEM). Use a CA dedicated to the ensemble: any certificate it signs can join the quorum.
  Each member's certificate must list its IP address (and host name) as subject alternative names.

Supply passwords and keys from a secret store such as Ansible Vault. They are written only to
files readable by the `zookeeper` user.

## How to use this playbook?

See this sample [playbook](https://github.com/AnsibleShipyard/ansible-galaxy-roles/blob/master/playbook.yml)
which shows how to use this playbook as well as others. It is part of [ansible-galaxy-roles](https://github.com/AnsibleShipyard/ansible-galaxy-roles) and
serves as a curation (and thus an example) of all our ansible playbooks.

## Our Other Mesos related playbooks

1. [ansible-mesos](https://github.com/AnsibleShipyard/ansible-mesos)
1. [ansible-marathon](https://github.com/AnsibleShipyard/ansible-marathon)
1. [ansible-chronos](https://github.com/AnsibleShipyard/ansible-chronos)
1. [ansible-zookeeper](https://github.com/AnsibleShipyard/ansible-zookeeper)

