To demonstrate our prototype, we have created a small tutorial. The goal of the tutorial is to get a feeling how the CLI of prototype verification engine works. 

### Load the Policy
To start, load the acme example into the Policy Verifier CLI.
```java -jar .\PolicyVerifierCLI.jar .\com.vanderhighway.grrbac.examples\examples\acme.grrbac -pall```

TODO: add image

This example contains the access control system of the fictitious ACME company. It's a simple system: there a just 2 users, 2 roles and a few demarcations and security zones. 

To explore the policy, there are various `show` commands. To get a basic overview, use the following command:

```
show basic #Shows TODO
```

To get more in-depth information about any part of the policy, specific commands can be used. 
```
show temporalgrantrules #Shows TODO
show securityzones #Shows TODO
show access #Shows TODO
show scenarios -example #Shows TODO
show smells #Shows TODO
show violations #Shows TODO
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

Smell gedetecteerd!

```
assign UR -user=Kevin -role=Visitor
```

```
add temporalcontext -name=OpenDay
add temporalcontextinstance -context=OpenDay -day=12_October_2020 -start=10:00 -end=17:00
```

Dit ging heel snel! Komt omdat we het incrementeel doen. We slaan heel veel op. Veel caching. 
Resultaat van aanpassingen bereken. Meer geheugen kost -> veel efficienter is. 

Huh, dat is apart. Valt open dag niet altijd op working hours?

```show scenarios -example```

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


