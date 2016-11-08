
The development machines are:

Lab4 (Assigned to Chris): 

    ssh -i /home/<username>/.ssh/osic_reliability root@XX.XX.XX.XX -p22224 -D9999 

Lab6 (Assigned to Turvey): 

    ssh -i /home/<username>/.ssh/osic_reliability root@XX.XX.XX.XX -p22226 -D9999 

Lab7 (Assigned to Dani and JP): 

    ssh -i /home/<username>/.ssh/osic_reliability root@XX.XX.XX.XX -p22227 -D9999 

Lab8 (Assigned to Sumant): 

    ssh -i /home/<username>/.ssh/osic_reliability root@XX.XX.XX.XX -p22228 -D9999 


If you do not have the osic_reliability ssh key, contact one of the other team members to get it.

The command above will log you onto the appropriate jump box.  The jump box is really only used for getting to the other machines.  Next, you will want to connect to the lab machine.  To do so execute:

    ssh lab


Rally config (per mrhillsman)

    {
        "admin": {
            "password": "openstack",
            "project_domain_name": "Default",
            "tenant_name": "admin",
            "user_domain_name": "Default",
            "username": "admin"
        },
        "auth_url": "http://172.29.236.100:5000/v3",
        "endpoint": null,
        "endpoint_type": "internal",
        "https_cacert": "",
        "https_insecure": false,
        "region_name": "",
        "type": "ExistingCloud"
    }


You need to install rally onto the lab machine.  

    wget -q -O- https://raw.githubusercontent.com/openstack/rally/master/install_rally.sh | bash

And set up the rally database:

    rally-manage db recreate
