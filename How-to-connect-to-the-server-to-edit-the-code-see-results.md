## Connecting via SSH
- The host is `50.116.25.253`
- The username for each of you is just your first name
- The password for all of you is just simply `password` (feel free to change it using `sudo passwd`)
- The main directory that you will be working in is the apache web root directory located at `/var/www/html/`.
- An example command to connect via the terminal would be `ssh matthew@50.116.25.253`.

## SSH Tunneling to see results
- To access the webserver via a web browser, use SSH tunneling by running the terminal command 

`ssh -L 8080:127.0.0.1:80 -N evan@50.116.25.253 -v` replacing my username with your username and then entering the password when it prompts you.

- You then enter in a web browser `127.0.0.1:8080` (you can add the file name after the `:8080` like a normal webserver ex. `127.0.0.1:8080/filename.html`)

- To access phpMyAdmin, enter in the browser `127.0.0.1:8080/phpmyadmin` with the username being `root` and the password being `mustang`.

## Connecting and editing code using your code editors

I assume most of you use visual studio code, so I will start with that since I use Atom currently.

# Visual Studio Code
- First, install [ftp-simple](https://marketplace.visualstudio.com/items?itemName=humy2833.ftp-simple) from the extensions panel on VSCODE.
- After installing, hit f1 to access the command bar and type `ftp-simple: Config`
- It will open up a config file, just simply change the credentials below to your username/password and copy/paste it into the file and hit save
```
[
	{
		"name": "TODO Host",
		"host": "50.116.25.253",
		"port": 22,
		"type": "sftp",
		"username": "yourName",
		"password": "password",
		"path": "/var/www/html",
		"autosave": true,
		"confirm": true
	}
]
```
- To open a file, simply hit `F1` again and then hit `simple-ftp: Open`, then hit `TODO Host` (or whatever name you gave it) and then open the file you want to edit that is listed in the webroot directory

- Edit an example file to make sure that the permissions work. If they do not work on the selected file, simply ssh into the server and run `sudo chmod 777 /var/www/html/yourfile.xyz` (The webroot directory by default has the permissions `777`, but any new file/directory created needs to be assigned these permissions as well. I know that this isn't the most secure way to give permissions, but it is the only way I found to edit it remotely)

- Upon saving a file, I noticed it asks you if you want to override the current file in the server, hit `Yes` and it will upload it and replace the file.
**Because of this, make sure that two people are not making changes to the same file at the same time as there will be conflicts.**

**If you use another code editor, or find a better extension, let me know and I will update this if needed.**