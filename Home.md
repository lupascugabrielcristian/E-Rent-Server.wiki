### Pre-requisites  
NPM, typescript compiler(tsc), Node

At the time the git repo was made I have these versions:   
1. NPM 6.1.0  
2. NODE 8.10.0  
3. tsc 2.7.2  
Installation: `sudo npm install typescript-compiler`

4. MongoDB  
Installation:  

`sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv 9DA31620334BD75D9DCB49F368818C72E52529D4  `

`echo "deb [ arch=amd64 ] https://repo.mongodb.org/apt/ubuntu bionic/mongodb-org/4.0 multiverse" | sudo tee /etc/apt/sources.list.d/mongodb-org-4.0.list    `

`sudo apt-get update   `

`sudo apt-get install -y mongodb-org    `

`sudo service mongod start`    



### Installation
Clone repository  
`git clone git@github.com:lupascugabrielcristian/E-Rent-Server.git`

Move into the project directory

Install required packages  
`npm install`

Compile typescript files  
`tsc`

Start the server   
`node build/index.js`
