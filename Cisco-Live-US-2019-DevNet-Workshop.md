## Puppet’s Secret Agent(less) Approach to Network Automation on IOS-XE [DEVWKS-1019]
Tuesday, June 11, 09:00 AM - 09:45 AM  
SDCC - Sails Pavilion, DevNet Workshop 5

Wednesday, June 12, 01:00 PM - 01:45 PM  
SDCC - Sails Pavilion, DevNet Workshop 5

### Objectives
The objectives of this workshop are:
* Provide brief introduction to Puppet
* Demonstrate how Puppet uses declarative intent for configuration management
* Deep dive into agentless Puppet
* Use Puppet Bolt for activities such as state validation and configuration persistence

### Workshop participation
The workshop provides equipment for 8 participants per day and leverages Cisco's [DevNet Sandbox](https://developer.cisco.com/site/sandbox/) environment.

Additional participants are welcome to join but will be required to reserve their own [Sandbox](https://devnetsandbox.cisco.com/RM/Diagram/Index/1b83c4bf-f63e-4e4b-9119-9b385751f1b6?diagramType=Topology) and perform [bootstrapping](#bootstrapping).

To participate with your own equipment please come prepared with:
* Computer with WiFi capability
* [Cisco AnyConnect](https://devnetsandbox.cisco.com/Docs/VPN_Access/AnyConnect_Installation_Guide.pdf) or OpenConnect VPN client installed
* SSH client
* [Modern web browser](https://puppet.com/docs/pe/latest/installing/supported_browsers.html)

___
## Workshop Instructions
The following are the step-by-step instructions for the workshop.  This is an instructor led workshop and instructor talking points are included in blockquotes.
>Instructor talking point

### Set up connection to DevNet Sandbox
Using AnyConnect information provided connect to the lab environment.  [Connection Guide](https://devnetsandbox.cisco.com/Docs/VPN_Access/AnyConnect_Connection_Guide.pdf)

### Login to Puppet Enterprise and CSR1000V
Puppet Enterprise Web Console
  * Address: **[https://10.10.20.20](https://10.10.20.20)**
  * Username: **admin**
  * Password: **puppet123**

Puppet Enterprise Shell (SSH)
  * IP: **10.10.20.20**
  * Username: **root**
  * Password: **cisco123**

CSR1000V CLI (SSH)
  * IP: **10.10.20.48**
  * Username: **cisco**
  * Password: **cisco_1234!**

### Resources in Puppet
> Explain how Puppet abstracts configuration into declarative Resources  
> Benefits of common language for resources  
> Infrastructure as code

1. Open Puppet Enterprise shell
2. Use `puppet device --resource` to view current MOTD as Puppet code
  ```shell
  [root@puppet ~]# puppet device --target csr1kv --resource banner
  ```
3. Use `puppet device --resource` with debugging to see CLI transformation of resource
  ```shell
  [root@puppet ~]# puppet device --target csr1kv --resource banner --debug
  ```

  > Overview about how we're converting IOS CLI into Puppet resources

### Facts in Puppet
> Explain what facts are and how Puppet gathers them  

1. Open Puppet Enterprise shell
2. Use `puppet device` to view CSR1000v facts
  ```shell
  [root@puppet ~]# puppet device --target csr1kv --facts
  ```

### Puppet Modules / Puppet Forge
> How Transports, Facts, and Resources abstractions are packaged and distributed

1. Navigate to Puppet Forge: https://forge.puppet.com/
2. Search for `cisco_ios` module
3. Open [puppetlabs-cisco_ios](https://forge.puppet.com/puppetlabs/cisco_ios) module
> Review information available for module
4. Open Puppet Enterprise Shell
5. View all installed modules
  ```shell
  [root@puppet ~]# puppet module list
  ```

### Puppet Enterprise Console
> Highlevel overview of information available in PE console

1. Open [Puppet Enterprise Web Console](https://10.10.20.20)
2. Navigate to `csr1kv` node and view Facts
3. View reports of `csr1kv` node

### Classifying Nodes with Puppet Enterprise

1. Open Puppet Enterprise shell
2. View content of **motd.pp** class
  ```shell
  [root@puppet ~]# cat /etc/puppetlabs/code/environments/production/modules/devnet_demo/manifests/motd.pp
  ```
  > Variables and code reuse
3. Open Puppet Enterprise Web Console
4. Navigate to `Configure/Classification`
5. Select `Add group`
6. Create new group named `demo`  
  ![class_group_demo](images/class_group_demo.png)
7. Select `Add membership rules` or the `demo` class itself  
  ![class_add_rules](images/class_add_rules.png)
8. Create rule to match `operatingsystem = cisco_ios` and select `Add rule`  
  ![class_rule_os](images/class_rule_os.png)
9. Select `Matching nodes` tab
10. Verify **csr1kv** is matched  
  ![class_match](images/class_match.png)  
11. Select `Configuration` tab
12. Enter class `devnet_demo::motd` and select `Add class`
13. Review parameters in class - they should match what was viewed in motd.pp  
  ![class_params_list](images/class_params_list.png)
14. Ensure there are '2' changes to commit, and press `Commit 2 changes`  
  ![commit_2](images/commit_2.png)
15. Open Puppet Enterprise shell
16. Execute `puppet device -v` to update **banner** on **csr1kv** device
  ```shell
  [root@puppet ~]# puppet device -v
  ```
  > Talk about how that demo class modified banner - motd
17. Use `puppet device --resource` to confirm **banner** on **csr1kv**
  ```shell
  [root@puppet ~]# puppet device --target csr1kv --resource banner
  ```

### Idempotence

1. Open Puppet Enterprise shell
2. Execute `puppet device -v`
  ```shell
  [root@puppet ~]# puppet device -v
  ```
  > Notice how no changes were made
3. Use `puppet device --resource` to confirm **banner** on **csr1kv**
  ```shell
  [root@puppet ~]# puppet device -v --target csr1kv --resource banner
  ```
> Discuss how Puppet ensures idempotent resources  
> Discuss how Puppet only manages the resources it is told to
4. Open Puppet Enterprise Web Console
5. Navigate to `Configure/Classification`
6. Select `demo` group
7. Navigate to `Configuration` tab
8. Select `motd` parameter of **devnet_demo::motd** class
9. Modify value and click `Add parameter`
10. Commit the change
  ![modify_class](images/modify_class.png)  
11. Open Puppet Enterprise shell  
12. Execute `puppet device -v` to update **banner** on **csr1kv** device
  ```shell
  [root@puppet ~]# puppet device -v
  ```
13. Use `puppet device --resource` to confirm **banner** on **csr1kv**
  ```shell
  [root@puppet ~]# puppet device -v --target csr1kv --resource banner
  ```
> Any issues or any questions before we move on?

### Corrective Change and No-Op
> Corrective vs intentional change  
> An introduction to No-Op

1. Open CSR1000v CLI
2. Enter configuration mode
  ```shell
  csr1000v# conf t
  ```
3. Modify **banner motd**
  ```shell
  csr1000v(config)# banner motd % changed via cli %
  csr1000v(config)# end
  ```
4. Open Puppet Enterprise shell
5. Execute `puppet device -v --noop` to trigger corrective change report
  ```shell
  [root@puppet ~]# puppet device -v --noop
  ```
6. Use `puppet device --resource` to confirm **banner** did not change on **csr1kv**
  ```shell
  [root@puppet ~]# puppet device -v --target csr1kv --resource banner
  ```
7. Open Puppet Enterprise Web Console
8. Navigate to `Inspect/Overview`
9. Note **corrective change** and **No-op** status of **csr1kv**
10. Select **Events** of **csr1kv** node  
  ![noop_corr_change_csr1kv](images/noop_corr_change_csr1kv.png)
11. Select `Corrective no-op change` event of `Banner[default]`  
  ![noop_event_corr_change](images/noop_event_corr_change.png)
> Note the change information
12. Open Puppet Enterprise shell
13. Execute `puppet device -v` to trigger corrective change
  ```shell
  [root@puppet ~]# puppet device -v
  ```
14. Use `puppet device --resource` to confirm **banner** updated on **csr1kv**
  ```shell
  [root@puppet ~]# puppet device -v --target csr1kv --resource banner
  ```
15. Open Puppet Enterprise Web Console
16. Note **corrective change** status of **csr1kv**
17. Select **Events** of **csr1kv** node  
  ![corr_change_csr1kv](images/corr_change_csr1kv.png)
18. Select `Corrective change` event of `Banner[default]`  
  ![event_corr_change](images/event_corr_change.png)

### Hiera
##### Separating the "how" from the "what"
> What Hiera is, and how hierarchical lookups makes Puppet code more reusable

1. Open Puppet Enterprise shell
2. View content of **ntp.pp** class
  ```shell
  [root@puppet ~]# cat /etc/puppetlabs/code/environments/production/modules/devnet_demo/manifests/ntp.pp
  ```
> Discuss iteration in the code  
3. View content of **common** data
  ```shell
  [root@puppet ~]# cat /etc/puppetlabs/code/environments/production/data/common.yaml
  ```
4. View content of node specific data for **csr1kv** node
  ```shell
  [root@puppet ~]# cat /etc/puppetlabs/code/environments/production/data/nodes/csr1kv.yaml
  ```
> Discuss how Hiera will use the content of this data file to populate the class  
5. Open Puppet Enterprise Web Console
6. Navigate to `Configure/Classification`
7. Select `demo` group
8. Navigate to `Configuration` tab
9. Enter class `devnet_demo::ntp` and select `Add class`
10. Ensure there is '1' change to commit, and press `Commit 1 change`  
  ![commit_1](images/commit_1.png)
11. Open Puppet Enterprise shell
12. Execute `puppet device -v` to add **ntp** entries on **csr1kv** device
  ```shell
  [root@puppet ~]# puppet device -v
  ```
  > Talk about how that class added multiple ntp_server entries
13. Use `puppet device --resource` to view all **ntp_server** resources on **csr1kv**
  ```shell
  [root@puppet ~]# puppet device -v --target csr1kv --resource ntp_server
  ```
14. Use `puppet device --resource` to look for specific **ntp_server** on **csr1kv**
  ```shell
  [root@puppet ~]# puppet device -v --target csr1kv --resource ntp_server 132.163.97.4
  ```
15. Use `puppet device --resource` to look for non-existent **ntp_server**  on **csr1kv**
  ```shell
  [root@puppet ~]# puppet device -v --target csr1kv --resource ntp_server time.puppet.com
  ```


### Puppet Enterprise Reports and Node Graph
1. Open Puppet Enterprise Web Console
2. Navigate to `Inspect/Overview`
3. Note **intentional change** status of **csr1kv**
4. Select **Events** of **csr1kv** node  
  ![int_change_csr1kv](images/int_change_csr1kv.png)
5. Select `Intentional change` event of `Ntp_server[132.163.97.4]`  
  ![event_int_change](images/event_int_change_19.png)
> Discuss how this information aids in troubleshooting  
> Discuss how source control of Puppet Code enhances change management 
6. Return to `Inspect/Overview`
7. Select **Node graph** of **csr1kv** node  
  ![int_change_csr1kv](images/int_change_csr1kv.png)
8. Explore the node graph
> Call attention to how different sources of configuration are represented
9. Select a `Ntp_server[*]` resource and view details
  ![node_graph](images/node_graph.png)

### Puppet Bolt
> An introduction to Puppet Bolt  
> Discuss how Bolt can be executed from a workstation

#### CLI invocation
1. Open Puppet Enterprise shell
3. List installed Tasks via `bolt task show`  
  ```shell
  [root@puppet ~]# bolt task show
  ```
4. View details of `cisco_ios::cli_command` task  
  ```shell
  [root@puppet ~]# bolt task show cisco_ios::cli_command
  ```
5. Execute an operational show command with `cisco_ios::cli_command` task  
  ```shell
  [root@puppet ~]# bolt task run cisco_ios::cli_command --nodes csr1kv command='sh int gi1'
  ```
> Discuss invocation against multiple nodes  
> Discuss machine readable vs human readable
6. Execute an operational show command with `cisco_ios::cli_command` task and raw output  
  ```shell
  [root@puppet ~]# bolt task run cisco_ios::cli_command --nodes csr1kv command='sh int gi1' raw=true
  ```

### Resource Purge
##### Time permitting
> Discuss when Purge is used

1. Open CSR1000v CLI
2. Enter configuration mode
  ```shell
  csr1000v# conf t
  ```
3. Add an additional **ntp server** (use an IP - the lab doesn't have DNS)
  ```shell
  csr1000v(config)# ntp server 1.1.1.1
  csr1000v(config)# end
  ```
4. Open Puppet Enterprise shell
5. Execute `puppet device -v`
  ```shell
  [root@puppet ~]# puppet device -v
  ```
  > Notice how no changes were made
6. Use `puppet device --resource` to view all **ntp_server** resources on **csr1kv**
  ```shell
  [root@puppet ~]# puppet device -v --target csr1kv --resource ntp_server
  ```
  > Note that puppet reports the new ntp server - despite the fact puppet did not create it
7. Open Puppet Enterprise Web Console
8. Navigate to `Configure/Classification`
9. Select `demo` group
10. Navigate to `Configuration` tab
11. Select `purge` parameter of **devnet_demo::ntp** class
12. Set value to `true` and click `Add parameter`
13. Commit the change
  ![modify_class](images/modify_class_purge.png)  
14. Open Puppet Enterprise shell  
15. Execute `puppet device -v` to purge (delete) any unmanaged **ntp_server** resources on **csr1kv** device
  ```shell
  [root@puppet ~]# puppet device -v
  ```
16. Use `puppet device --resource` to confirm **ntp_server** is no longer present on **csr1kv**
  ```shell
  [root@puppet ~]# puppet device -v --target csr1kv --resource ntp_server
  ```
17. Use `puppet device --resource` to confirm **ntp_server** is no longer present on **csr1kv**
  ```shell
  [root@puppet ~]# puppet device -v --target csr1kv --resource ntp_server 1.1.1.1
  ```
___
### Bootstrapping
This information is **only** for additional participants (or those who would like to go through this workshop on their own time).

Sandbox reservation requires 10 mins to complete; bootstrapping requires 15-25 minutes to complete (depending on lab bandwidth).

1. Reserve [IOS XE Programmability with NETCONF Sandbox](https://devnetsandbox.cisco.com/RM/Diagram/Index/1b83c4bf-f63e-4e4b-9119-9b385751f1b6?diagramType=Topology)
2. Connect to Sandbox via AnyConnect per provided e-mail instructions
3. SSH to sandbox CentOS server
    * IP: **10.10.20.20** (After VPN connection)
    * Username: **root**
    * Password: **cisco123**
4. Deactivate existing python environment
```bash
(python2) [root@localhost sbx_iosxe]# deactivate
```
5. Download and execute bootstrap script  
_**Note**: the use `nohup` ensures bootstrapping completes even if SSH connection is interrupted_
```bash
[root@localhost sbx_iosxe]# cd ~
[root@localhost ~]# git clone https://github.com/shermdog/devnet_bootstrap_clus_19.git
[root@localhost ~]# cd devnet_bootstrap_clus_19/
[root@localhost devnet_bootstrap_clus_19]# nohup ./bootstrap.sh &
```
6. Monitor / Confirm bootstrapping completes
```bash
[root@localhost devnet_bootstrap_clus_19]# tail -f nohup.out
Setting hostname...
Downloading Puppet Enterprise...
<snip>
Bootstrapping complete.
```