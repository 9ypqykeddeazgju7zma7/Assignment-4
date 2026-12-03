# Assignment 4 – Cloud Lab: Web Page Querying PostgreSQL on a Separate AWS VM

*Setup guide for a web VM and a database VM in the same subnet*

<img src="images/image1.png" alt="Diagram: a single web server VM connected to a database" width="209">

## Overview

This guide sets up two Ubuntu Server 24.04 EC2 instances in the same VPC subnet:

- **Web VM**: Apache serves one PHP page that queries the database.
- **DB VM**: PostgreSQL accepts connections only from the web VM over private IPs. For this lab it also has a public IP, for SSH and package installs.

Traffic flow: Browser → Web VM (Apache, port 80) → DB VM (PostgreSQL, port 5432, private IP only).

You can replace these placeholders with your own values if you like:

| Item              | Example value |
|-------------------|---------------|
| Web VM private IP | 10.0.1.10     |
| DB VM private IP  | 10.0.1.20     |
| Database name     | appdb         |
| Database user     | appuser       |
| Database password | p4ssw0rd      |

You can find each instance’s private IP in the EC2 console under the instance details.

## What you will submit

**Submit a PDF file that contains the 4 screenshots requested below. Each screenshot should have a caption below it explaining what the screenshot shows.**

## Step 0: Start your Lab Environment

### Creating virtual machine on AWS

Open AWS academy LMS and connect to the learner lab. Start the learner lab and click on AWS icon. Steps are shown below

1. Login to your **AWS Academy** account
2. Click on the Course Box (AWS Academy **Learner Lab**)

   <img src="images/image2.png" alt="AWS Academy dashboard with the Learner Lab course box highlighted" width="284">

3. Modules
4. Learner Lab

   <img src="images/image3.png" alt="AWS Academy Modules page with the Learner Lab link highlighted" width="426">

5. Start Lab, wait for AWS to become Green (this will take a few minutes).

   <img src="images/image4.png" alt="Learner Lab page with the Start Lab button highlighted" width="487">

   - Click on Green button

     <img src="images/image5.png" alt="Learner Lab status bar with the AWS indicator" width="440">

   - You are in.

Once the lab is loaded, you will get the learner lab interface from where you can select **EC2**

<img src="images/image6.png" alt="AWS Console Home with EC2 highlighted" width="504">

## Step 1: Create the security groups

Create two security groups, one per VM, in the same VPC you will use for the instances in Step 2. The lettered steps show how, and the lists after them give the rules for each group.

**a.** Open **EC2 → Security Groups → Create security group**.

**b.** Enter the name (`web-sg`), a short description, and choose the VPC you will use for the instances. You should only have one VPC so choose that one.

**c.** Add the inbound rules listed below for that group, then click **Create security group**.

**d.** Repeat for `db-sg`. Create web-sg first, because db-sg refers to it.

**Web security group (`web-sg`)**

- Inbound: TCP 80 and 443 from `0.0.0.0/0`
- Inbound: TCP 22 from your own IP only (choose **My IP** as Source Type)
- Outbound: allow all (default)

<img src="images/image7.png" alt="Create security group page for web-sg showing its inbound and outbound rules" width="634">

**Database security group (`db-sg`)**

- Inbound: TCP 5432 with the source set to **web-sg** (pick the security group itself, not an IP range)

  <img src="images/image8.png" alt="Inbound rule for port 5432 with web-sg selected as the source" width="402">

- Inbound: TCP 22 from your own IP only (choose **My IP** as Source Type)
- No other inbound rules, and never a rule open to `0.0.0.0/0`

The default network ACL already allows traffic inside the subnet.

<img src="images/image9.png" alt="db-sg inbound rules: port 5432 from web-sg and port 22 from My IP" width="624">

Verify that your security groups were created by clicking on the **Security Groups** link on the left sidebar:

<img src="images/image10.png" alt="Security Groups list showing web-sg and db-sg" width="624">

> 📷 **TAKE A SCREENSHOT (1/4) SHOWING THE TWO SECURITY GROUPS YOU CREATED.**

> [!NOTE]
> **Note on the DB VM’s public IP**
>
> Keep in mind that normally we would keep the DB VM off the internet by not assigning it a public IP address. In this lab we will assign it a public IP address though so we can install packages and for easy access for the students.

## Step 2: Create the two EC2 instances

In the AWS console, open **EC2 → Instances → Launch instances**. Launch two instances, one at a time, with the same OS, key pair, VPC and subnet.

### Web VM

1. Name: `web-vm`.
2. Application and OS image: **Ubuntu Server 24.04 LTS**. If you get the following message, click **Confirm changes**.

   <img src="images/image11.png" alt="Warning message asking to confirm changes, with the Confirm changes button highlighted" width="424">

3. Instance type: `t3.micro` (enough for this guide).
4. Key pair:

   **a.** Choose **Create new key pair**, name it `webapp-key`, type RSA, and set the private key file format to `.ppk` (the format PuTTY uses).

   <img src="images/image12.png" alt="Create key pair dialog with the name webapp-key, type RSA and format .ppk" width="352">

   **b.** Save the downloaded `webapp-key.ppk` file. You will reuse this key for both VMs.

5. Network settings:

   **a.** Click **Edit**, then choose the VPC you used for the security groups and a subnet, and **remember which subnet you picked**.

   **b.** Set **Auto-assign public IP** to **Enable**.

   **c.** For the firewall, choose **Select existing security group** and pick **web-sg** (created in Step 1).

6. Storage: leave the default 8 GiB.
7. Click **Launch instance**.

   <img src="images/image13.png" alt="Launch an instance page for web-vm with the Ubuntu Server 24.04 LTS image selected" width="571">

   <img src="images/image14.png" alt="Instance type t3.micro and key pair webapp-key selected" width="624">

   <img src="images/image15.png" alt="Network settings with the VPC, subnet, public IP enabled and web-sg selected" width="624">

### DB VM

1. Name: `db-vm`.
2. Use the same image, instance type and key pair (`webapp-key`) as the web VM.
3. Network settings:

   **a.** Click **Edit** and choose the **same VPC and the same subnet** as the web VM.

   **b.** Set **Auto-assign public IP** to **Enable**, so you can connect to the DB VM from your computer in this lab.

   **c.** Choose the **db-sg** security group (created in Step 1).

4. Storage: leave the default 8 GiB (increase it if you expect much more data).
5. Click **Launch instance**.

   <img src="images/image16.png" alt="Launch an instance page for db-vm with the Ubuntu Server 24.04 LTS image selected" width="557">

   <img src="images/image17.png" alt="db-vm instance type, key pair and network settings with db-sg selected" width="624">

### Write down the IP addresses

When both instances show **Running**, select each one and **note these values**:

- Web VM: private IPv4 address and public IPv4 address
- DB VM: private IPv4 address and public IPv4 address
- Tip: You can get the private address of each machine in PuTTY by using the `ip a` command.

  <img src="images/image18.png" alt="PuTTY terminal showing the output of the ip a command" width="542">

Use them in place of the example addresses (**10.0.1.10 and 10.0.1.20**) in the rest of the guide.

<img src="images/image19.png" alt="Instance summary page showing the private and public IPv4 addresses" width="615">

> 📷 **TAKE A SCREENSHOT (2/4) SHOWING THE TWO INSTANCES YOU CREATED:**

<img src="images/image20.png" alt="Instances list showing web-vm and db-vm in the Running state" width="624">

## Step 3: Connect to both VMs with PuTTY

On your Windows computer, use PuTTY to connect to each VM directly. Have your `webapp-key.ppk` file ready, and keep two PuTTY windows open, one for each VM.

### Web VM

**a.** Open **PuTTY**. On the **Session** page, enter `ubuntu@WEB-VM-PUBLIC-IP` as the Host Name (replace **WEB-VM-PUBLIC-IP** with the web VM’s public IP address). Leave the port at 22 and the connection type as SSH.

**b.** In the left menu, go to **Connection → SSH → Auth → Credentials** (in older PuTTY versions, **Connection → SSH → Auth**). Next to **Private key file for authentication**, click **Browse** and select `webapp-key.ppk`.

**c.** Go back to the **Session** page, type `web-vm` in **Saved Sessions**, and click **Save**.

**d.** Click **Open**. Click **Accept** if PuTTY shows a host key alert. The prompt changes to something like `ubuntu@ip-10-0-1-10`, which means you are now on the web VM.

### DB VM

**a.** Open a second PuTTY window. On the **Session** page, enter `ubuntu@DB-VM-PUBLIC-IP` as the Host Name (replace **DB-VM-PUBLIC-IP** with the DB VM’s public IP address).

**b.** Under **Connection → SSH → Auth → Credentials**, select the same `webapp-key.ppk` file.

**c.** Go back to the **Session** page, type `db-vm` in **Saved Sessions**, and click **Save**.

**d.** Click **Open** and click **Accept** if PuTTY shows a host key alert. The prompt changes to something like `ubuntu@ip-10-0-1-20`, which means you are now on the DB VM.

### Set the hostnames

**a.** In the web VM window, change the hostname to **lastname-web-vm**. So if your last name is Smith, run:

```bash
sudo hostname smith-web-vm
```

<img src="images/image21.png" alt="PuTTY terminal after running sudo hostname web-vm, with the new name in the prompt" width="455">

**b.** In the DB VM window, change the hostname to **lastname-db-vm**:

```bash
sudo hostname smith-db-vm
```

Run `hostname` to check the result. Your prompt shows the new name the next time you connect. The name lasts until the VM reboots, and `sudo` may print an unable to resolve host warning, which is harmless.

Type `exit` to leave a VM when you are finished. To connect again later, open PuTTY, select the `web-vm` or `db-vm` saved session, and click **Load** and then **Open**.

If PuTTY says No supported authentication methods available or Access denied, check that the user name is `ubuntu` and that the private key file is `webapp-key.ppk`. If the connection times out, check that the security group of that VM allows port 22 from your current IP address (web-sg for the web VM, db-sg for the DB VM).

## Step 4: Install PostgreSQL on the DB VM

**a.** Connect to the DB VM (see Step 3) and run:

```bash
sudo apt update
sudo apt install -y postgresql
```

**b.** Make PostgreSQL listen on the private IP and allow only the web VM to connect (**use your own IPs**):

```bash
sudo -u postgres psql -c "ALTER SYSTEM SET listen_addresses = 'localhost,10.0.1.20';"
echo 'host appdb appuser 10.0.1.10/32 scram-sha-256' | sudo tee -a "$(sudo -u postgres psql -t -A -c 'SHOW hba_file;')"
sudo systemctl restart postgresql
```

**c.** Check that PostgreSQL is listening on the private IP:

```bash
ss -tln
```

You should see **10.0.1.20**:5432 in the output.

## Step 5: Create the database, user and a 20-row products table

Run these on the DB VM (change one of the products to be your full name, so we can search for it later and take a screenshot to show that you completed this assignment. For example, you might change **Desk Lamp** to **Bob Smith** before pasting the code into PuTTY):

```bash
sudo -u postgres psql <<'SQL'
CREATE USER appuser WITH PASSWORD 'p4ssw0rd';
CREATE DATABASE appdb OWNER appuser;
SQL

sudo -u postgres psql -d appdb <<'SQL'
CREATE TABLE products (
  product_id INTEGER PRIMARY KEY,
  product_name TEXT NOT NULL,
  price NUMERIC(10,2) NOT NULL
);
INSERT INTO products (product_id, product_name, price) VALUES
  (1001, 'Wireless Mouse', 24.99),
  (1002, 'Mechanical Keyboard', 89.50),
  (1003, 'USB-C Hub', 39.95),
  (1004, '27-inch Monitor', 229.00),
  (1005, 'Laptop Stand', 34.99),
  (1006, 'Webcam 1080p', 49.99),
  (1007, 'Noise-Cancelling Headphones', 149.00),
  (1008, 'Bluetooth Speaker', 59.90),
  (1009, 'External SSD 1TB', 99.99),
  (1010, 'Portable Charger', 29.95),
  (1011, 'Desk Lamp', 27.50),
  (1012, 'Ergonomic Chair', 249.00),
  (1013, 'Standing Desk', 399.00),
  (1014, 'Wi-Fi Router', 79.99),
  (1015, 'Smart Plug', 14.99),
  (1016, 'HDMI Cable 2m', 9.99),
  (1017, 'Surge Protector', 22.49),
  (1018, 'USB Microphone', 74.00),
  (1019, 'Graphics Tablet', 119.00),
  (1020, 'Phone Stand', 12.95);
GRANT SELECT ON products TO appuser;
SQL
```

The web app user only gets SELECT, which is enough for a read-only page. Grant INSERT or UPDATE later only if the page needs them.

## Step 6: Test the connection from the web VM

On the web VM, install the PostgreSQL client and query the database:

```bash
sudo apt update
sudo apt install -y postgresql-client
psql -h 10.0.1.20 -U appuser -d appdb -c 'SELECT * FROM products ORDER BY product_id;'
```

Enter the password when asked. You should see all 20 products. If it hangs or fails, see [Troubleshooting](#troubleshooting) below before continuing.

> 📷 **TAKE A SCREENSHOT (3/4) SHOWING THE RESULT OF THE TEST.**

<img src="images/image22.png" alt="psql output listing all 20 products" width="463">

## Step 7: Install Apache and PHP, then create the page

**a.** In your web VM session (see Step 3), install Apache and PHP, and remove the default Apache page (it would otherwise be shown instead of ours):

```bash
sudo apt update
sudo apt install -y apache2 php libapache2-mod-php php-pgsql
sudo rm /var/www/html/index.html
```

**b.** Create the page (replace the IP and password with your own):

```bash
sudo tee /var/www/html/index.php > /dev/null <<'EOF'
<?php
$q = trim($_GET['q'] ?? '');
$db = new PDO('pgsql:host=10.0.1.20;port=5432;dbname=appdb;connect_timeout=5', 'appuser', 'p4ssw0rd', [PDO::ATTR_ERRMODE => PDO::ERRMODE_EXCEPTION]);
$stmt = $db->prepare('SELECT product_id, product_name, price FROM products WHERE product_name ILIKE :q ORDER BY product_id');
$stmt->execute([':q' => '%' . $q . '%']);
$rows = $stmt->fetchAll(PDO::FETCH_ASSOC);
?>
<!DOCTYPE html>
<html>
<head>
  <meta charset='utf-8'>
  <meta name='viewport' content='width=device-width, initial-scale=1'>
  <title>Products</title>
  <style>
    body { font-family: Arial, sans-serif; background: #f4f6f8; margin: 0; padding: 2rem; color: #222; }
    .card { max-width: 700px; margin: 0 auto; background: #fff; padding: 1.5rem 2rem; border-radius: 8px; box-shadow: 0 2px 8px rgba(0,0,0,0.1); }
    h1 { margin-top: 0; color: #1f4e79; }
    form { margin-bottom: 1rem; }
    input[type=text] { padding: 0.5rem; width: 60%; border: 1px solid #bbb; border-radius: 4px; }
    button { padding: 0.5rem 1rem; background: #1f4e79; color: #fff; border: 0; border-radius: 4px; cursor: pointer; }
    table { width: 100%; border-collapse: collapse; }
    th, td { padding: 0.6rem; text-align: left; border-bottom: 1px solid #ddd; }
    th { background: #1f4e79; color: #fff; }
    tr:nth-child(even) td { background: #f4f6f8; }
    th:last-child, td:last-child { text-align: right; }
  </style>
</head>
<body>
  <div class='card'>
    <h1>Products from PostgreSQL</h1>
    <form method='get'>
      <input type='text' name='q' value='<?= htmlspecialchars($q, ENT_QUOTES) ?>' placeholder='Search products by name'>
      <button type='submit'>Search</button>
    </form>
    <?php if (count($rows) === 0): ?>
    <p>No products found.</p>
    <?php else: ?>
    <table>
      <tr><th>Product ID</th><th>Product name</th><th>Price</th></tr>
      <?php foreach ($rows as $r): ?>
      <tr>
        <td><?= htmlspecialchars($r['product_id']) ?></td>
        <td><?= htmlspecialchars($r['product_name']) ?></td>
        <td>$<?= number_format($r['price'], 2) ?></td>
      </tr>
      <?php endforeach; ?>
    </table>
    <?php endif; ?>
  </div>
</body>
</html>
EOF
```

**c.** Restart Apache:

```bash
sudo systemctl restart apache2
```

## Step 8: Test from your browser

**a.** Open `http://WEB-VM-PUBLIC-IP` (replace **WEB-VM-PUBLIC-IP** with the web VM’s public IP address). You should see a table of the 20 products from the DB VM.

**b.** To search, type part of a product name (for example `mouse`) in the box and click Search. The search ignores upper and lower case. Clear the box and search again to see all products.

<img src="images/image23.png" alt="Browser showing the Products from PostgreSQL web page with the search box and product table" width="344">

> 📷 **TAKE A SCREENSHOT (4/4) SHOWING THE RESULT OF SEARCHING FOR YOUR NAME.**

## Optional next steps

- **HTTPS:** put an Application Load Balancer with a free ACM certificate in front of the web VM.
- **Secrets:** keep the DB password in AWS Secrets Manager instead of in the page.
- **Backups:** schedule EBS snapshots or `pg_dump` on the DB VM.

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| `ssh` to the DB VM times out | db-sg has no port 22 rule for your current IP address | Add or update the rule, then connect to the DB VM’s public IP again |
| `apt update` hangs on the DB VM | The DB VM has no public IP, or its subnet has no route to the internet | Check that the DB VM has a public IPv4 address and that the subnet’s route table has a route to an internet gateway |
| `psql` hangs, then times out | db-sg has no 5432 rule from web-sg, or the wrong IP is used | Fix the db-sg inbound rule and use the DB VM’s private IP |
| Connection refused | PostgreSQL is not listening on the private IP | Run `sudo -u postgres psql -c 'SHOW listen_addresses;'`, restart PostgreSQL, and look for 5432 with `ss -tln` |
| no pg_hba.conf entry for host | The pg_hba.conf line is missing or has the wrong IP, database or user | Fix the line, then run `sudo systemctl reload postgresql` |
| password authentication failed | Wrong password or user | Run `ALTER USER appuser WITH PASSWORD 'new-password';` as the postgres user and update the page |
| permission denied for table products | Missing GRANT | Run `GRANT SELECT ON products TO appuser;` in appdb as the postgres user |
| Default Apache page still shows | The default index.html still exists | Run `sudo rm /var/www/html/index.html` |
| PHP code shows as text, or could not find driver | The PHP module or php-pgsql is missing | Install the packages, then run `sudo systemctl restart apache2` |
| Blank page or HTTP 500 | PHP or database error | Check `sudo tail -n 20 /var/log/apache2/error.log` |
