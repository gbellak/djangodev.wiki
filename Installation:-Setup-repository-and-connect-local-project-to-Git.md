# Setup Git  
a. Install Git for windows 64-bit   
b. Generate SSH key -if needed- for the workstation -Before generating a new SSH key, you should have checked for existing SSH keys:    
` $  ls -al ~/.ssh `    
key generation:   
`$ ssh-keygen -t rsa -b 4096 -C "gbellak11@gmail.com" `(default options/ passphrase recommended)

c. Add new ssh key in profile (found in ./ssh/id_rsa.pub)   
d. Create a new repository on Githubfor the project     
e. Initiate git repository on the workstation in the project file (e.g. via Git gui- create new repository, or in git bash:$ git init)    
f. do an initial commit:    
`$ git commit -m "first commit" `      
g. point the updates to the remote repository on github:   
`git remote add origin git@github.com:gbellak/djangodev.git`   
h. push the files to the remote repository on github     
`$ git push -u origin master`