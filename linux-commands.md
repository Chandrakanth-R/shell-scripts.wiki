* Add the remote host under known_hosts  

  ```
  ssh -o StrictHostKeyChecking=no user@something.example.com uptime
  ```

* Search for a file

  ```
  find / -iname name-of the-file
  ```

* Search a text in all the files of a folder

  ```
  grep -r "text" /path/to/directory
  ```

* Count occurrence of a string in vi

  `%s/pattern//gn`

* Check disk usage by folders

  `du -hs * | sort -rh | head -5`

* Bundle to a file

  `tar -cvf file-name.tgz files-to-be-added`
	
* Open the bundle

  `tar -xvf file-name.tgz`
	
* To view the contents without unzipping it

  `tar -tf file-name.tgz`

