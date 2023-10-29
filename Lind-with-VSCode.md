# Step 1: Connect to NYU VPN

If you are on campus and using the NYU network, you can skip Step 1.

1. Install openconnect:

`$ sudo apt-get install openconnect network-manager-openconnect network-manager-openconnect-gnome`

2. Connect:

`$ sudo openconnect vpn.nyu.edu`

Then follow the instructions

# Step 2: Install Remote - SSH on VSCode

1. Open Extensions in VScode and find `Remote - SSH` 

2. After installation, click the 'connect' button located at the bottom-left corner and connect to the Lind server. (Should appear as `lind-server.engineering.nyu.edu`)

# Step 3: Install Docker on VScode

1. Open Extensions in VScode and find `Docker`

# Step 4: Modify Lind source code in VScode

1. Click Docker icon on the left side-bar

2. Find your container and start working