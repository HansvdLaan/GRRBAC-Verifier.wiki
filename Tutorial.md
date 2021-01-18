To demonstrate our prototype, we have created a small tutorial. The goal of the tutorial is to get a feeling how the CLI of prototype verification engine works. We expect that the reader has read our thesis before following this tutorial. We will not explain the GR-RBAC formalism.  

### Load the Policy
To start, load the acme example into the Policy Verifier CLI.

```java -jar .\PolicyVerifierCLI.jar .\com.vanderhighway.grrbac.examples\examples\acme.grrbac -pall```

TODO: add image

This example contains the access control system of the fictitious ACME company. It's a simple system: there a just 2 users, 2 roles and a few demarcations and security zones. 

The policy can be explored with the `show` command. To get a basic overview, use the following commands:

```
show basic # Shows the set of Users, Roles, Demarcations, Permissions and UR, RSD and DP.
show access # Shows USO
```

The show command can be used to get more in-depth information about any part of the policy. Some other interesting
commands include: 
```
show temporalgrantrules # Shows the set of temporal grant rules
show securityzones # Shows information about the security zones
show scenarios -example #Shows the set of scenarios and an example when each one occurs
show smells # Shows the found policy smells
show violations # Shows the found user-defined authorization constraint violations
````

More information about show and any other command can be obtained by appending `help`.

```
show help 
````

### Scenario 1: Organize an Open Day
ACME wants to organize an open day. Kevin, one of the employees friends, would like to visit. 
Let's facilitate that! 

To start, add a new user called Kevin and create a new role called Visitor. 
```
add user -name=Kevin
add role -name=Visitor
```

What swell... our first policy smell! After each change, the policy verifier checks if all authorization constraints are still and if changes introduce policy smells. The engine checks for 9 types of policy smells: Unused Roles/Demarcations/Permissions, Zombie Demarcations/Permissions, God Users/Roles and Ignored Role/Demarcation Inheritance. We refer to our thesis for more information about them,

As the name of this smell indicates, we have an unused role. Let's solve this smell by assigning the Visitor role to Kevin.

```
assign UR -user=Kevin -role=Visitor
```
And like that, the smell disappears. 

Now onto the next part. We need to define when the open day takes place and give the visitor role permissions 

```
add temporalcontext -name=OpenDay
add temporalcontextinstance -context=OpenDay -day=12_October_2020 -start=8:00 -end=17:00
```

When we add the new temporal context, X new scenarios are found. The OpenDay context overlaps with the WorkingHours, LunchBreaks and Always contexts.

We should grant the visitor access to the lobby and the open office during the open day. 
Let's add a temporal grant rule which does this. 

```
add temporalgrantrule -command=grant -context=OpenDay -name=TGR-OpenDay -role=Visitor -dem=Orange -priority=3
```

Finally, let's check if Kevin has the correct access.

```
show access -user=Kevin
```

Yes! and voila! We have modified the policy to facilitate an open day.


### Check Authorization Constraints
One of the most interesting aspect of the GR-RBAC policy verifiers is that one can define and incrementally check many types of user-defined authorization constraints. To get an overview of all supported commands, please use the following command:

```add constraint -help```

To illustrate, let us add a user-permission Separation of Duty (SoD) constraint 
```add constraint SoDUP -perm1=BreakRoom -perm2=Kitchen -context=Always -name=Constraint1```

Please recall that all violations can be seen with the following command:
```show violations```

Now when we change the policy, the verifier will incrementally check the constraints are still respected after every change. 
```assign DP -dem=Green -permission=Kitchen```
In the same line, after every change the verifier will incrementally check if the found violations still hold. 
```deassign DP -dem=Green -permission=Kitchen```

### Lock & Unlock the front door


