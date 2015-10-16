#Introduction/History

During development I had one running instance (i-fe10d807), with a public IP address 54.77.57.28. On this instance ran both the scikic frontend and the inference engine (API).

#Setting up image for the front end and inference API:

1) Create instance
- Ubuntu Server 14.04 LTS (HVM), SSD Volume Type - ami-47a23a30 (64 bit)
- Change security group to "production front end" (! You can only change the security group at this stage !)
- server type: t2.micro

2) edit .ssh/config on local machine so you have access (via public key encryption)
The following steps will eventually be achieved by running the install config_frontend script [todo]

3) Copy all the files to (and create your) your public_html folder

4) Setup apache to run python:

    sudo apt-get install apache2
    sudo a2enmod cgi
    sudo service apache2 restart

add:
    <Directory /home/*/public_html>
        Options ExecCGI
        AddHandler cgi-script .cgi
    </Directory>
to /etc/apache2/sites-enabled/000-default.conf

and in /etc/apache2/mods-enabled, run:
    sudo ln -s ../mods-available/userdir.load userdir.load
    sudo ln -s ../mods-available/userdir.conf userdir.conf
    sudo service apache2 restart

4.5)
to do substitute:
    DocumentRoot /var/www/html
with
    DocumentRoot /home/ubuntu/public_html


5) Install anaconda
    wget https://3230d63b5fc54e62148e-c95ac804525aac4b6dba79b00b39d1d3.ssl.cf1.rackcdn.com/Anaconda-2.2.0-Linux-x86_64.sh
    sudo bash Anaconda-2.x.x-Linux-x86_64.sh

6) adjust index.cgi so #! points at new anaconda python [should be done now it points to #!/usr/bin/env python]

7) change permission of index.cgi (e.g. 755) [done in repo already]

8) Install various modules.
    conda install -c pymc pymc
    conda install -c https://conda.binstar.org/jjhelmus pyproj
    pip install overpy
    pip install pyshp
    sudo apt-get update
    sudo apt-get install libgeos-dev
    conda install geos
    conda install shapely

9) Create a folder (outside webroot) for your scikic data. Alter config.py to point to it.

10) Start setting up the databases etc.
go to the webroot. Run:
    python setup.py

11) Make database files and folder writable for apache:
    chmod 777 ~/scikic_data
    chmod 666 ~/scikic_data/*.db

12) Setup ssh,
    sudo a2enmod ssl
    sudo a2ensite default-ssl
    sudo service apache2 restart

modify default-ssl.conf in /etc/apache2/sites-enabled, with:
                        ##Mike's change to make cgi work for ssl
                    <Directory /home/*/public_html>
                        Options ExecCGI
                        AddHandler cgi-script .cgi
                    </Directory>
inside the <VirtualHost> section.

Also change:
                SSLCertificateFile      /etc/ssl/certs/scikic_org.crt
                SSLCertificateKeyFile /etc/ssl/private/scikic_org.key


13) Run local freegeoip api:
- start a screen session
- su freegeoip (password: GTs05VqG1q!)
- cd ~
- ./freegeoip
- detach
- test: http://54.77.57.28:8080/

14) Set up a volume for data
- Type: General purpose, Size: 20 Gb, Snapshot id: leave blank

15) Attach to our instance
 (see http://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ebs-attaching-volume.html)
right click on the volume and click attach... etc

    lsblk (to get the name of the device)
    sudo mkfs -t ext4 /dev/xvdf
    #sudo fdisk /dev/xvdf  (not sure this is necessary)
    sudo mkdir /mnt/api-data
    sudo mount /dev/xvdf /mnt/api-data/

16) Alter apache configuration to use my anaconda install
    export PATH=/home/ubuntu/anaconda/bin:$PATH
    export NLTK_DATA=/home/ubuntu/api_data/nltk_data

##Suggestions from website

MultiAZ for High Availability
AWS RDS: AWS manage a relational database for me
Don’t use Multi-Region
Use Billing Alerts

##Other configuration notes

THIS BIT ALL FAILED AS I CAN'T SET UP THE MX RECORDS (NEIL REGISTERED THE DOMAIN)
14) Configuring email so we can get the SSL certificate registered
follow: https://help.ubuntu.com/community/Postfix
15) Installed alpine
sudo apt-get install alpine
----

We need to use http validation:
https://support.comodo.com/index.php?/Default/Knowledgebase/Article/View/791/16/alternative-methods-of-domain-control-validation-dcv
- contact namecheap support. They send a hash. Add this to scikic.org's root, and then they can validate and send the certificates etc.

You'll get the certificates in an email, copy to /etc/ssl/... (as below):

edit /etc/apache2/sites-enabled/default-ssl.conf
There are three lines that need changing:
                SSLCertificateFile      /etc/ssl/certs/ssl-cert-snakeoil.pem
                SSLCertificateKeyFile /etc/ssl/private/ssl-cert-snakeoil.key
                #SSLCertificateChainFile /etc/apache2/ssl.crt/server-ca.crt
Need to become:
                SSLCertificateFile /path/to/your_domain_name.crt
                SSLCertificateKeyFile /path/to/your_private.key
                SSLCertificateChainFile /path/to/DigiCertCA.crt
hint, previously just used:
                SSLCertificateFile      /etc/ssl/certs/ml_sheffield_ac_uk.crt
                SSLCertificateKeyFile /etc/ssl/private/ml_sheffield_ac_uk.key
so I now set them to:
                SSLCertificateFile      /etc/ssl/certs/scikic_org.crt
                SSLCertificateKeyFile /etc/ssl/private/scikic_org.key
copying the files to the right places,
then 

apachectl configtest

then
apachectl stop
apachectl start

===========
Setting up rewrite:
sudo a2enmod rewrite

Making it work with 
#!/usr/bin/env python

edit sudo nano /etc/apache2/envvars

add the following to make apache use my anaconda install (change to point at where anaconda is...)
export PATH=/home/ubuntu/anaconda/bin:$PATH

###David's Suggestions
- If front end needs expanding use company "cloud flare" to do session sticky
- Organise into LoadBalancer -> FrontEnd -> LoadBalancer -> BackEnd
- In future consider using FLASK for creating an API service
- Use an S3 bucket for write-only (only from one location too) service
- Update Instance to update ubuntu, so keep data etc separately
- To set up CloudFormation: Lets us set up the whole thing non-manually.

###To do
1. Finish [[install script]] for backend
2. Configure Volume (and mounting)
3. Set up a launch configuration for this
4. Set up the auto scaling group
5. Set up the load balancer

##Autoscaling Groups 
https://docs.aws.amazon.com/AutoScaling/latest/DeveloperGuide/GettingStartedTutorial.html
###First create an AMI
1. Create AMI from backend volume described above: http://docs.aws.amazon.com/AWSEC2/latest/UserGuide/creating-an-ami-ebs.html (on the EC2 instance page, select the instance and under actions choose Image->Create Image) Maybe tell it to delete both volumes after use?
2. Click EC2->Launch Configurations->Create Autoscaling group->Create Launch configuration->My AMIs->Backend
, etc.
It will take a while.

###Load Balancer
The next thing that's needed is the load balancer.
1. I created it with just HTTP
2. Used the "production backend" security group
3. Pointed the ping path at /~ubuntu/scikic/api.cgi
4. Didn't add any instances or tags

###Launch Configuration
Once the AMI is available...
1. make the LC

###Autoscaling Group
1. Fairly obvious stuff, used west-1b in subnet list
2. Under advanced details, choose: Receive traffic from Elastic Load Balancer
