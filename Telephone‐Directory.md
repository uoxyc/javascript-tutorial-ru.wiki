[Welcome to the Telephone-Directory wiki!](https://github.com/barionleg/Telephone-Directory/wiki/Home)


https://barionleg.github.io/Telephone-Directory/index.html

<img width="956" height="211" alt="image" src="https://github.com/user-attachments/assets/da4d1655-62dc-4147-925e-32487e492871" />

<img width="939" height="315" alt="image" src="https://github.com/user-attachments/assets/35a6a87a-bdcd-4c22-8bf6-d314ff484e4e" />


# Telephone-Directory


telephone book based on MS ActiveDirectory
![folder](https://habrastorage.org/files/4e5/337/cda/4e5337cda41346bdbfc00c8096675eaf.png)

## require
+ [nodejs](https://nodejs.org/)
+ [node-webkit](http://nwjs.io/)
+ [activedirectory](https://github.com/gheeres/node-activedirectory)

## usage
1. first of all install [node-webkit](http://nwjs.io/)
2. download and unpack ~~last [release](https://github.com/titulus/Telephone-Directory/releases)~~ [master](https://github.com/titulus/Telephone-Directory/archive/master.zip)
3. install dependencies `npm i`
4. [configure](#settingsjson)  `settings.json`
5. run `path\to\nw path\to\telephone-directory`

## convert into exe

Use [Web2Executable](https://github.com/jyapayne/Web2Executable).

----
## </a>settings.json
```json
{
     "dn": "ldap://example.com"
    ,"dc": "dc=example,dc=com"
    ,"user": "username@example.com"
    ,"pass": "password"
    ,"groupname": "Employees"
}
```

* `dn` - valid LDAP url. You can use domain name, domain-controller name or domain-controller IP after `ldap://`
* `dc` - baseDN for entry to looking for
* `groupName` - name of security group which includes every employee
* `user`, `pass` - username & password for user with **read** permission
