## Role Management
Configure roles that are self-assignable, be paid with mekos, and etc. on your server.

### Commands
`>iamlist [page number]` - Displays list of assignable roles. <br>
`>iam <role>` - Assigns yourself the role from `>iamlist` if you meet the requirements. <br>
`>iamnot <role>` - Removes a role from `>iamlist` that you have.

### Explanation of `>configrole`
**Method 1:** <br>
Type `>configrole` and follow along. <br>
![](https://cdn-images-1.medium.com/max/600/1*XWHon5oLbk1xbGbwp778Mw.gif)

**Method 2:** <br>
Less user-friendly way, but you can write it all in one line. <br>
`>configrole <role name> <arguments>` <br>
Arguments: <br>
`-automatic:(true/false)` - Sets whether the role is given when the person levels up. <br>
`-optable:(true/false)` - Sets whether the role will be displayed in `>iamlist` <br>
`-level-required:(number)` - Sets level requirement to obtain or assign role in `>iamlist` <br>
`-role-required:(role name)` - Sets what other role is required to obtain the role <br>
`-price:(amount)` - Sets amount of mekos needed to buy the role in. (Owner of server gets the mekos) `>iamlist` <br>
**Examples:**<br>
`>configrole "Nerd" -level-required:5 -automatic:true`<br>
`>configrole "Rich" -optable:true -price:1000000`