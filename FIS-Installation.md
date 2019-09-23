# 1. Node.js Installation
Step1: https://nodejs.org/en/download/
<br>
Step2: Installation confirm
<br>
`node -v`
<br>
`npm -v`


# 2. FIS Installation
Step1: `npm install -g fis`
<br>
Step2: Installation confirm
<br>
`fis -v`

### Issue
##### Description
> npm WARN checkPermissions Missing write access to /usr/local/lib/node_modules
> <br>
> npm ERR! path /usr/local/lib/node_modules
> <br>
> npm ERR! code EACCES
> <br>
> npm ERR! errno -13
> <br>
> npm ERR! syscall access
> <br>
> npm ERR! Error: EACCES: permission denied, access '/usr/local/lib/node_modules'
> <br>
> npm ERR!  { [Error: EACCES: permission denied, access '/usr/local/lib/node_modules']
> <br>
> npm ERR!   stack:
> <br>
> npm ERR!    'Error: EACCES: permission denied, access \'/usr/local/lib/node_modules\'',
> <br>
> npm ERR!   errno: -13,
> <br>
> npm ERR!   code: 'EACCES',
> <br>
> npm ERR!   syscall: 'access',
> <br>
> npm ERR!   path: '/usr/local/lib/node_modules' }
> <br>
> npm ERR! 
> <br>
> npm ERR! The operation was rejected by your operating system.
> <br>
> npm ERR! It is likely you do not have the permissions to access this file as the current user
> <br>
> npm ERR! 
> <br>
> npm ERR! If you believe this might be a permissions issue, please double-check the
> <br>
> npm ERR! permissions of the file and its containing directories, or try running
> <br>
> npm ERR! the command again as root/Administrator (though this is not recommended).

##### Solution
`npm config get prefix`  
`npm root -g`  
`npm bin -g`  
`ls -l /usr/local/lib`  
> drwxr-xr-x  3 root      wheel   96  9 20 22:49 node_modules

`sudo chown -R $(whoami) $(npm root -g)`

`ls -l /usr/local/lib`

> drwxr-xr-x  3 corgi  wheel   96  9 20 22:49 node_modules