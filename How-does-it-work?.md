Main task of this program is find users between you and target. 
Algorithm consists from few steps. At start we build two trees with you and with target start nodes. In each step we retrieve a "package" of users that relative to one of two trees. After adding this package to tree we check if retrieved users contains users from another tree. When user that contains in another tree will be found algorithm would stop.

So, let's work of algorithm in pictures.

1. Select a target.

  ![](https://github.com/IRA-Team/SixHandshakes/blob/master/_wiki/How%20does%20it%20work/01.jpg)

2. Retrieve your friends.

  ![](https://github.com/IRA-Team/SixHandshakes/blob/master/_wiki/How%20does%20it%20work/02.jpg)

3. Check if someone of friends is target.

  ![](https://github.com/IRA-Team/SixHandshakes/blob/master/_wiki/How%20does%20it%20work/03.jpg)

4. Retrieve target friends.

  ![](https://github.com/IRA-Team/SixHandshakes/blob/master/_wiki/How%20does%20it%20work/04.jpg)

5. Check if someone of target friends is your friend or you.

  ![](https://github.com/IRA-Team/SixHandshakes/blob/master/_wiki/How%20does%20it%20work/05.jpg)

6. Retrieve friends of your friends.

  ![](https://github.com/IRA-Team/SixHandshakes/blob/master/_wiki/How%20does%20it%20work/06.jpg)

7. Check if someone of friends of your friends is target friend or target.

  ![](https://github.com/IRA-Team/SixHandshakes/blob/master/_wiki/How%20does%20it%20work/07.jpg)

8. Retrieve friends of target friends.

  ![](https://github.com/IRA-Team/SixHandshakes/blob/master/_wiki/How%20does%20it%20work/08.jpg)

9. Check if someone of friends of target friends is friend of your friends, your friend or me. Yes, this step sounding like patter :) But wait! We found it!

  ![](https://github.com/IRA-Team/SixHandshakes/blob/master/_wiki/How%20does%20it%20work/09.jpg)

10. Iterate trees to find chains from you to found user and from target to found user.

  ![](https://github.com/IRA-Team/SixHandshakes/blob/master/_wiki/How%20does%20it%20work/10.jpg)

11. Build full chain.

  ![](https://github.com/IRA-Team/SixHandshakes/blob/master/_wiki/How%20does%20it%20work/11.jpg)

That's all. In case, when such user will not be found, the last step of retrieving and checking of friends of friends of your friends will be started. If after this step such user will not be found algorithm would stop, because you are lucky and relatives between you and target are not found.