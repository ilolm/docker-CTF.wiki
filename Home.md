# Docker CTF - Official WriteUp

## 1. Enumeration

### 1.1 Port Scanning

As always, I started with basic enumeration using `rustscan` / `nmap`.

Right away, something felt off: **two SSH services were running at the same time**. That’s not something you normally see on a clean system, so I made a mental note to come back to it later.

<p align="center">
  <img src="https://github.com/user-attachments/assets/8a38e9bd-751f-4dc1-94d4-4b1547ac5e15" width="500" />
  <br><br>
  <img src="https://github.com/user-attachments/assets/a37ec6d8-7845-4e49-8a0f-428b802defc9" width="700" />
</p>

---

### 1.2 Web Application

Next, I checked the web service running on port 8080:

```
http://docker.thm:8080
```

The page showed a simple login form. No fancy functionality, no extra pages — which usually means the authentication logic itself is the attack surface.

<p align="center">
  <img src="https://github.com/user-attachments/assets/e285900e-a404-4a8e-b400-52e966251f0d" width="700" />
  <br><br>
  <img src="https://github.com/user-attachments/assets/a2efc8e4-dbde-47bb-b627-1ff959c047a0" width="700" />
  <br><br>
  <img src="https://github.com/user-attachments/assets/0d8a9a60-1731-47ad-b712-8eebcd7eeee7" width="700" />
</p>

---

## 2. Database Credentials (SQL Injection)

Since we got a hint in `robots.txt`, I tried a few basic SQL injection payloads.

Using the username `king`, I was able to bypass authentication almost immediately. The application clearly wasn’t sanitizing user input properly.

<p align="center">
  <img src="https://github.com/user-attachments/assets/8befecfb-d941-4105-92e9-4567303ee68a" width="400" />
</p>

After logging in, the application leaked **database credentials**, which was exactly what I needed to move forward.

<p align="center">
  <img src="https://github.com/user-attachments/assets/13b925ab-fc72-4743-8ead-1f2d21b1545b" width="700" />
</p>

---

## 3. Flag 1 – `user.txt`

### MySQL Access

With valid database credentials in hand, I connected directly to MySQL:

```bash
mysql -u [REDACTED] -p -h docker.thm --skip-ssl
```

<p align="center">
  <img src="https://github.com/user-attachments/assets/0a48f994-2073-4ee2-95ef-4bf5bdfa2f89" />
  <br><br>
  <img src="https://github.com/user-attachments/assets/b9521619-7653-4f3a-852e-e4bd207a8017" width="600" />
</p>

Inside the database, I found two users with **MD5-hashed passwords**. There was even a hint pointing toward `crackstation.net`, so cracking them didn’t take long.

Once I had the plaintext passwords, I tried them against SSH — and it worked.

<p align="center">
  <img src="https://github.com/user-attachments/assets/18863aab-c102-4a7a-a500-1bc1c46fdd3a" width="600" />
  <br><br>
  <img src="https://github.com/user-attachments/assets/7db0ef9d-66e4-4187-b8fe-b136388a828a" width="500" />
</p>

---

## 4. Flag 2 – `gleb.txt`

After logging in, I started looking around the home directory and quickly noticed a folder called `docker-web`.

Inside it was a `docker-compose.yaml` file. One file led to another, and eventually I ended up checking `nginx.Dockerfile` — where I found **Gleb’s password hardcoded in plain text**.

<p align="center">
  <img src="https://github.com/user-attachments/assets/2ce9cb87-040f-48d5-aab6-132dada43b0e" width="600" />
</p>

According to the Docker configuration, Gleb’s SSH service was exposed on **port 23**, which explains the second SSH service we saw during enumeration.

```bash
ssh gleb@docker.thm -p 23
```

<p align="center">
  <img src="https://github.com/user-attachments/assets/a2c7fffb-7561-4493-95ab-a6bbd7a8d6f8" />
</p>

---

## 5. Flag 3 – `rebeca.txt`

With access as Gleb, I started checking for privilege escalation opportunities.

Running basic checks revealed something very dangerous: `/usr/bin/find` had the **SUID bit set**, and it was owned by the user **rebeca**.

That’s a classic misconfiguration.

<p align="center">
  <img src="https://github.com/user-attachments/assets/cbece948-db7b-4349-8626-7391dc95e2f4" width="600" />
</p>

Using `find`, I spawned a shell as rebeca:

```bash
find . -exec /bin/bash -p \; -quit
```

<p align="center">
  <img src="https://github.com/user-attachments/assets/956b03ae-88d1-436b-a8e4-56ba80a683a1" />
</p>

---

## 6. Flag 4 – `docker-root.txt`

The shell I had wasn’t very clean, so I decided to pivot properly.

I copied Rebeca’s SSH private key and logged in normally.

<p align="center">
  <img src="https://github.com/user-attachments/assets/bcb177fd-0f7b-4b55-a9da-e06dc018078b" width="800" />
  <br><br>
  <img src="https://github.com/user-attachments/assets/ca2fdbbe-fc19-4559-87e0-5abb832da228" width="500" />
</p>

Once logged in, I checked sudo permissions and noticed that Rebeca could run `nano` as root.

That’s more than enough to fully escalate. I edited `/etc/sudoers` and gave Rebeca full sudo access:

```bash
sudo nano /etc/sudoers
```

```
rebeca ALL=(ALL) NOPASSWD: ALL
```

<p align="center">
  <img src="https://github.com/user-attachments/assets/973fa9ef-95c5-465c-892a-8d94f60b5839" width="900" />
</p>

At this point, I had **root inside the Docker container**.

---

## 7. Flag 5 – `root.txt` (Host Escape)

Getting root inside the container wasn’t the end goal — the final challenge was escaping to the **host machine**.

While poking around `/home/gleb`, I noticed an `html` directory that looked suspicious. It turned out to be a **volume mounted from the host**.

Inside it was a `logs` directory. Any file created there showed up on the host with **UID 0 and GID 0**.

That’s a huge red flag.

### Escaping the Container

On the host machine, I copied `/bin/bash` into the mounted directory:

```bash
cp /bin/bash /home/king/docker-web/html/logs/bash
```

Back inside the container, I changed the ownership and set the SUID bit:

```bash
chown root:root /home/gleb/html/logs/bash
chmod +s /home/gleb/html/logs/bash
```

Returning to the host, all permissions were preserved.

Executing that binary instantly dropped me into a **root shell on the host system**.

<p align="center">
  <img src="https://github.com/user-attachments/assets/5caf4ae3-ae15-4df0-80f1-3aac1ecee976" />
  <br><br>
  <img src="https://github.com/user-attachments/assets/cf971ff3-3722-40ee-a03a-99b6511724bc" />
</p>

---