Main task of this program is find users between you and target. 
Algorithm consists from few steps. At start we build two trees with you and with target start nodes. In each step we retrieve a "package" of users that relative to one of two trees. After adding this package to tree we check if retrieved users contains users from another tree. When user that contains in another tree will be found algorithm would stop.

So, let's work of algorithm in pictures.
1. Select a target.
2. Retrieve your friends.
3. Check if someone of friends is target.
4. Retrieve target friends.
5. Check if someone of target friends is your friend or you.
6. Retrieve friends of your friends.
7. Check if someone of friends of your friends is target friend or target.
8. Retrieve friends of target friends.
9. Check if someone of friends of target friends is friend of your friends, your friend or me. Yes, this step sounding like patter :) But wait! We found it!
10. Iterate trees to find chains from you to found user and from target to found user.
11. Build full chain.

That's all. In case, when such user will not be found, the last step of retrieving and checking of friends of friends of your friends will be started. If after this step such user will not be found algorithm would stop, because you are lucky and relatives between you and target are not found.