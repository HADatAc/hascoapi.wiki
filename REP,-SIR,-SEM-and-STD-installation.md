## Step 1 - Install composer and module dependencies

Install the **composer**:
```bash
sudo apt install composer
```

Access the Drupal path and install REP module dependencies:
```bash
cd /var/www/html/drupal
sudo composer require 'drupal/key'
```

After type the sudo password, you should receive the following output:

![Pasted image 20240605160318](https://github.com/HADatAc/hascoapi/assets/5778109/0eedc79c-a3c7-457b-8fc3-3a368cb71f2a)

Type **yes** and you should receive the following output:

![Pasted image 20240605160417](https://github.com/HADatAc/hascoapi/assets/5778109/f6ae21f7-fb3a-467a-aaad-aa90ca02ea74)

## Step 2 - Install REP, SIT, SEM and STD drupal modules

Create and access a directory to install **REP**, **SIR**, **SEM**, and **STD** as external Drupal modules.
```bash
sudo mkdir /var/www/html/drupal/modules/custom
cd /var/www/html/drupal/modules/custom
sudo git clone https://github.com/HADatAc/rep.git
sudo git clone https://github.com/HADatAc/sir.git
sudo git clone https://github.com/HADatAc/sem.git
sudo git clone https://github.com/HADatAc/std.git
```


## Step 3 - Enable modules on Drupal

1. Access the **yourdomain.com** in browser and click on **Extend** tab.

![Screenshot from 2024-06-05 16-17-32](https://github.com/HADatAc/hascoapi/assets/5778109/a02b91ba-4019-4d93-a7fc-562a95df0f07)

2. Scroll to the end.

![Screenshot from 2024-06-05 16-19-32](https://github.com/HADatAc/hascoapi/assets/5778109/d0b423c0-3ef0-4185-8479-f0d95bb8411b)

3. Select the following modules.

![Screenshot from 2024-06-05 16-19-46](https://github.com/HADatAc/hascoapi/assets/5778109/7da1ecc6-88d3-495f-98b0-d342f1cbd6d1)

4. Click on **install**.

![Screenshot from 2024-06-05 16-20-02](https://github.com/HADatAc/hascoapi/assets/5778109/59b52c5c-0542-4ceb-ab10-22867ec3c54b)

5. The following message will be returned to you.

![Screenshot from 2024-06-05 16-20-36](https://github.com/HADatAc/hascoapi/assets/5778109/a261b64e-34f6-49e5-85d8-db30b27a464c)

6. Scrolling to the end, you'll see the respective modules checked. Click on **Back to site**.

![backStie](https://github.com/HADatAc/hascoapi/assets/5778109/bc62555b-8db9-47a2-8178-1b7a21514d4e)

7. The REP, SIR, SEM, and STD will be installed.

![Screenshot from 2024-06-05 16-21-31](https://github.com/HADatAc/hascoapi/assets/5778109/b6d63e9b-430d-4fc8-bdb2-862f6072b4a8)
