We were graciously provided with an actual physical access control system's authorization model, authentication model and building topology by Nedap. We used this system to benchmark our prototype. According to their security experts, it is representative of physical access control systems of small-medium enterprises. 

The anonymized policy can be found in [here](https://github.com/HansvdLaan/GRRBAC-Verifier/tree/master/com.vanderhighway.grrbac.examples/benchmark). For privacy and security reasons, we can not disclose the name of the company who's access control system we were provided with. 

### Overview:
The authorization model has 237 (unique) users, 164 roles (of which 141 created in a translation step), 93 demarcations (i.e. groups of permissions, of which 52 created in a translation step) and 160 permissions. The translated building topology consists of 420 security zones of which 260 representing rooms and 160 representing access-controlled door sides. Regarding the (computed) relations, we have |UR| = 674, |DP| = 530, |USD| = 181160, |USP| = 490489, |RSD| = 22934 and |RSP| = 64587. For more information regarding this policy, we refer to the thesis. 

<img src="https://i.imgur.com/2TtHqtY.png" width="80%" height="80%">

![](https://i.imgur.com/on5f7HC.png)

### Tip:
Please note that although in the dataset itself no distinction is made whether the security zone represent a room or a doorside this can easily be deduced! The security zones representing rooms do not have any temporal authentication rules associated with them which protect/lock the security zone. 

If you would like to use this dataset for your own research but some crucial information is missing, do not hesitate to contact me. We might be able to arrange something. 