To demonstrate our prototype, we have created a small tutorial. The goal of the tutorial is to get a feeling how the CLI of prototype verification engine works. We expect that the reader has read our thesis before following this tutorial: we will not explain the GR-RBAC formalism here.  

### Load the Policy
To start, load the acme example into the Policy Verifier CLI.
```java -jar .\PolicyVerifierCLI.jar .\com.vanderhighway.grrbac.examples\examples\acme.grrbac -pall```

TODO: add image

This example contains the access control system of the fictitious ACME company. It's a simple system: there a just 2 users, 2 roles and a few demarcations and security zones. 

To explore the policy, there are various `show` commands. To get a basic overview, use the following commands:

```
show basic #Shows the set of Users,Roles,Demarcations,Permissions and UR, RSD and DP.
show access #Shows USO
```

To get more in-depth information about any part of the policy, commands can be used showing data about specific parts of the system. 
```
show temporalgrantrules #Shows the set of temporal grant rules
show securityzones #Shows information about the security zones
show scenarios -example #Shows the set of scenarios
show smells #Shows the found policy smells
show violations #Shows the found user-defined authorization constraint violations
````

More information about any command can be obtained by appending `help`.
```
show help 
````


### Scenario 1: Organize an Open Day
ACME wants to organize an open day. Kevin, one of the employees friends, would like to visit. 
Let's facilitate that! 

To start, add a new user called Kevin and create a new Visitor role. 
```
add user -name=Kevin
add role -name=Visitor
```

What swell... our first policy smell! After each change, the policy verifier checks if all authorization constraints are still and if changes introduce policy smells. The engine checks for X types of policy smells: XXX. For more information about each of them, we refer the reader to our thesis. 

As the name of this smell indicates, we have an unused role.
Let's solve this smell by assigning the Visitor role to Kevin.

```
assign UR -user=Kevin -role=Visitor
```
And like that, the smell disappears.

Now onto the next part. We need to define when the open day takes place and give the visitor role permissions 

```
add temporalcontext -name=OpenDay
add temporalcontextinstance -context=OpenDay -day=12_October_2020 -start=8:00 -end=17:00
```

When we add the new temporal contexts, we can that new scenarios are found. 

Now onto the last part. We should grant the visitor access to the lobby and the open office during the open day. 
Let's add a rule which does this.
```
add temporalgrantrule -command=grant -context=OpenDay -name=TGR-OpenDay -role=Visitor -dem=Orange -priority=3
```

Let's check if Kevin has the correct access.

```
show access -user=Kevin
```

And voila! We have modified the policy to facilitate an open day.


### Check Authorization Constraints
Heel veel constraints die je kan toevoegen.
```add constraint -help```

Simpele: Binding of Duty Users / .grrbac.
```add constraint BoDUP -perm1=BreakRoom -perm2=Kitchen -context=Always -name=Constraint1```
```show violations```

```assign DP -dem=Green -permission=Kitchen```
Hier gaat ineens heel veel mis!
```deassign DP -dem=Green -permission=Kitchen```

### Lock & Unlock the front door


