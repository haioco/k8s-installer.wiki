1 master node as a control plane

2 worker nodes

### Requirment :

#### Software requirment :
3 VMs with Ubuntu 18.04 or ubuntu 20.04

#### Hardware requirment :
at least 2GB Memory and 2Cores CPU with 20GB HDD

in this tutorial we have 3 nodes that they have internet access and they have private ip address:
><pre>
>master 192.168.1.3
>worker1 192.168.1.4
>worker2 192.168.1.5
></pre>
all of nodes should have root access with password.

we will install ansible on master node so it should has ssh access to all of the worker nodes.

### edit hosts files
before start edit hosts files and add these lines end of them

```ssh
nano /etc/hosts
```
add these lines to end of file

><pre>
>192.168.1.3 master
>192.168.1.4 worker1
>192.168.1.5 worker2
></pre>

### create ssh access from master node to workers

```ssh
ssh-keygen
```
><pre>
>Enter
>Enter</pre>

```ssh 
ssh-copy-id root@192.168.1.3
```
><pre>yes
>type root password
></pre>
```ssh
ssh-copy-id root@192.168.1.4
```
><pre>yes
>type root password</pre>
```ssh
ssh-copy-id root@192.168.1.5
```
><pre>
>yes
>type root password</pre>

### install ansible

in this tutorial we will use from ansible and playbook so we need to install ansible on master node

```ssh
sudo apt update
sudo apt-get install ansible
```
### clone the latest version of project:

```ssh
cd ~
git clone https://github.com/haioco/k8s-installer.git
cd k8s-installer/SingleMaster/
```

### edit ansible hosts file

to edit ansible hosts files run this command:

```ssh
nano ~/k8s-installer/SingleMaster/hosts
```

add these lines to hosts file:

><pre>[masters]
>master ansible_host=192.168.1.3 ansible_user=root
>[workers]
>worker1 ansible_host=192.168.1.4 ansible_user=root
>worker2 ansible_host=192.168.1.5 ansible_user=root
>[all:vars]
>ansible_python_interpreter=/usr/bin/python3
></pre>

now you can test it to make sure that everything work perfect!

```ssh
ansible -i hosts all -m ping -u root
```
now you should see this output in terminal:
><pre>master | SUCCESS => 
>{
>    "changed": false, 
>    
>    "ping": "pong"
>
>}
>worker1 | SUCCESS => 
>{
>    "changed": false,
>     
>    "ping": "pong"
>
>}
>worker2 | SUCCESS => 
>{
>    "changed": false, 
>    
>    "ping": "pong"
>
>}
></pre>

### create a sudo user in all of nodes

we need to create a sudo user (passwordless) in all of nodes so create a new file initial.yml with this content:

```ssh
- hosts: all
  become: yes
  tasks:
    - name: create the 'ubuntu' user
      user: name=ubuntu append=yes state=present createhome=yes shell=/bin/bash

    - name: allow 'ubuntu' to have passwordless sudo
      lineinfile:
        dest: /etc/sudoers
        line: 'ubuntu ALL=(ALL) NOPASSWD: ALL'
        validate: 'visudo -cf %s'

    - name: set up authorized keys for the ubuntu user
      authorized_key: user=ubuntu key="{{item}}"
      with_file:
        - ~/.ssh/id_rsa.pub
```

run the playbook with this command:

```ssh
ansible-playbook -i hosts ~/kube-cluster/initial.yml
```
### install some dependencies in all of

now we need to install some dependencies in all of nodes so create a new file kube-dependencies.yml with this content:

```ssh
- hosts: all
  become: yes
  tasks:
   - name: install Docker
     apt:
       name: docker.io
       state: present
       update_cache: true

   - name: install APT Transport HTTPS
     apt:
       name: apt-transport-https
       state: present

   - name: add Kubernetes apt-key
     apt_key:
       url: https://packages.cloud.google.com/apt/doc/apt-key.gpg
       state: present

   - name: add Kubernetes' APT repository
     apt_repository:
      repo: deb http://apt.kubernetes.io/ kubernetes-xenial main
      state: present
      filename: 'kubernetes'

   - name: install kubelet
     apt:
       name: kubelet=1.24.2-00
       state: present
       update_cache: true

   - name: install kubeadm
     apt:
       name: kubeadm=1.24.2-00
       state: present

- hosts: master
  become: yes
  tasks:
   - name: install kubectl
     apt:
       name: kubectl=1.24.2-00
       state: present
       force: yes
```

run the playbook with this command:

```ssh
ansible-playbook -i hosts ~/kube-cluster/kube-dependencies.yml
```
### initialize master node

we need to use from kubeadm to create pod network and initialize the cluster on master node so crate a new file master.yml with this content:

```ssh
- hosts: master
  become: yes
  tasks:
    - name: initialize the cluster
      shell: kubeadm init --pod-network-cidr=10.244.0.0/16 >> cluster_initialized.txt
      args:
        chdir: $HOME
        creates: cluster_initialized.txt

    - name: create .kube directory
      become: yes
      become_user: ubuntu
      file:
        path: $HOME/.kube
        state: directory
        mode: 0755

    - name: copy admin.conf to user's kube config
      copy:
        src: /etc/kubernetes/admin.conf
        dest: /home/ubuntu/.kube/config
        remote_src: yes
        owner: ubuntu

    - name: install Pod network
      become: yes
      become_user: ubuntu
      shell: kubectl apply -f https://raw.githubusercontent.com/flannel-io/flannel/master/Documentation/kube-flannel.yml >> pod_network_setup.txt
      args:
        chdir: $HOME
        creates: pod_network_setup.txt
```

* we use from flannel for networking in k8s . you can use from other solution such as Calico or other third party network's drivers .
to initialize master node run master playbook with this command:

```ssh
ansible-playbook -i hosts ~/kube-cluster/master.yml
```

### join workers to clusters

after that we need to prepare workers so create a new file workers.yml with this content:

```ssh
- hosts: master
  become: yes
  gather_facts: false
  tasks:
    - name: get join command
      shell: kubeadm token create --print-join-command
      register: join_command_raw
    - name: set join command
      set_fact:
        join_command: "{{ join_command_raw.stdout_lines[0] }}"
- hosts: workers
  become: yes
  tasks:
    - name: join cluster
      shell: "{{ hostvars['master'].join_command }} >> node_joined.txt"
      args:
        chdir: $HOME
        creates: node_joined.txt
```
 
for joining workers to the cluster run workers playbook with this command:

```ssh
ansible-playbook -i hosts ~/kube-cluster/worker.yml
```
### running test

now switch user to ubuntu in master node or login with ubuntu user:

```ssh
ssh ubuntu@192.168.1.3
```

then run kubectl to see status:

```sh
kubectl get nodes
```

result should be as same as below:

><pre>NAME      STATUS   ROLES           AGE     VERSION
>master    Ready    control-plane   2m36s   v1.24.2
>worker1   Ready    < >          47s     v1.24.2
>worker2   Ready    < >          47s     v1.24.2
></pre>

### Deploy a project

now we can deploy a project with k8s cluster.for example for nginx you can run these commands on master node:

```sh
kubectl create deployment nginx --image=nginx
kubectl expose deploy nginx --port 80 --target-port 80 --type NodePort
```

you can confirm that nginx is runnig on workers with this command:

```ssh
kubectl get services
```