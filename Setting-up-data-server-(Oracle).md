## Instructions on how to host zarr image data on Oracle Cloud for free:



1. Make an Oracle Cloud Infrastructure account for personal use.You will need to input your email, phone number, and card details, and i think there may be an 80p charge for signing up. The service is entirely free afterwards if you only use resources that are “always free”.

2. Once in account, go to the hamburger menu in the top left. Go to compute -> instances. Click create instance.

2.1. Basic Information
Name the instance something memorable, e.g. my_instance. Leave the default selected availability domain and advanced options alone. Click change image, click ubuntu, scroll down, find the latest minimal ubuntu image which isn’t aarch64. I.e. choose the UPPER one of these:
<img width="989" height="105" alt="Screenshot From 2025-09-08 12-14-09" src="https://github.com/user-attachments/assets/1a017e6e-1b7f-49f4-9463-02a43794743e" />

When you get to change shape, confirm you have this one, and find it if not: 
<img width="1025" height="400" alt="Screenshot From 2025-09-08 12-14-24" src="https://github.com/user-attachments/assets/721d94e6-0227-47f6-a02d-fbc8aab54edb" />

Note: “View estimated cost” at the bottom will likely say something like £1.60 a month. Ignore this as that is the price for the resource beyond your free limits. You are allowed unlimited time with up to 2 VMs with this shape.
Leave advanced options alone. 
There is the small chance it complains that this image is not available within the current availability domain. In this case, try one of the others offered earlier. When satisfied, click Next.

2.2. Security
Leave defaults. Click Next.

2.3. Networking
Leave VNIC name blank. Select create new virtual cloud network, and leave all defaults. Give it a memorable name (e.g. my_vcn). You should also create a new public subnet and give that a memorable name (e.g. my_subnet).
Leave advanced options alone.
**IMPORTANT**: Under add SSH keys, select “generate a key pair for me”, and click download **private** key. Save this somewhere as you won’t ever be given it again! It is required for ssh’ing in later.

2.4. Storage
Leave defaults as they are. Click next.

2.5. Review
Should look like this:
<img width="1025" height="876" alt="Screenshot From 2025-09-08 12-14-42" src="https://github.com/user-attachments/assets/73233a63-a0bf-4ec9-8bc7-4f8b7095ae8f" />


If all ok, click create.


3. Go back to the hamburger menu in the top left. Go to networking -> virtual cloud networks. Click the link to my_vcn. Click the security tab. Under security lists, click the link for default security list for my_vcn. Click the tab for security rules. Click add ingress rules. Fill in Source CIDR with 0.0.0.0/0 and fill in Destination Port Range with 5500. Put a description e.g. “for AIDA server”
4. Access the server from your local terminal by SSH. To do this, you will need to find the public IP of the server (find it in compute -> instances -> my_instance), and also note the file location of the key file you downloaded earlier. Then the terminal command is:  
ssh -i <path_to_private_key> ubuntu@<public_ip>
5. You need to upload a zarr store to host and serve it on port 5500. You can do this for example via the following: 
5.1. paste the provided [server.py](http://server.py/) into the zarr store folder
5.2. upload the whole folder via scp. The command should be run in a local terminal (not ssh) and looks as follows:
```scp -r -i <path_to_private_key> <path_to_zarr_store_folder> ubuntu@<public_ip>:```
(This will take a while. Go outside.)
5.3. Using ssh, navigate to the directory containing [server.py](http://server.py/) on the cloud machine. Run it using python3 [server.py](http://server.py/).
5.4. At this stage, check you are able to access the file over the net: paste http:/<public_ip>:5500/ into your browser url field and press enter. Hopefully you will see the following - otherwise, you should retrace your steps.
<img width="731" height="396" alt="Screenshot From 2025-09-08 12-14-58" src="https://github.com/user-attachments/assets/182535f8-011e-45d0-b4e2-8856a64ed8a8" />


You may need to run some terminal commands to bypass firewalls.
A server restart seems to fix most issues though (go to oracle cloud, the instance, and in the top right click actions -> reboot). You will have to ssh in again after.

Once this works, stop [server.py](http://server.py/) and instead run the following:
```
sudo apt install npm
sudo npm install pm2 -g
pm2 start server.py --name "zarr-server" --interpreter python3
pm2 startup
```

This command will output another command that you **must copy and paste** back into your terminal to execute it. This is a critical step! The output will look something like this:

[PM2] To setup the Startup Script, copy/paste the following command:
```
sudo env PATH=$PATH:/home/user/.nvm/versions/node/v18.17.1/bin /home/user/.nvm/versions/node/v18.17.1/lib/node_modules/pm2/bin/pm2 startup systemd -u user --hp /home/user
```

Run the command that PM2 provides you. Then run `pm2 save`.
(server will now continue to run when you close the ssh connection).

Great! Now you can go to AIDA-3D and paste in your link when loading zarr data. You can also replace the exampleUrl variable in `src/components/loader/index.tsx` with your shiny new http:/<public_ip>:5500/
