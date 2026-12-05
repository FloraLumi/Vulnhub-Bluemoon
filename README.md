# Vulnhub Bluemoon Walkthrough

**Attacker IP:** `192.168.100.78`  
**Target IP:** `192.168.100.77`

**References:**
- https://medium.com/@amandogra4867/bluemoon-2021-a-deep-walkthrough-from-zero-to-root-8d72c033b5b9
- https://blog.razrsec.uk/vulnhub-bluemoon-walkthrough/

---

## 1. Environment Setup & Host Discovery

Before launching any scans, I started the BlueMoon target virtual machine and checked my local network interface (`ifconfig`) to confirm my attacker IP (`192.168.100.78`) and avoid scanning my own machine.

<img width="940" height="697" alt="BlueMoon VM login screen" src="https://github.com/user-attachments/assets/4a4cfd4e-67e9-4bd2-9773-a7d1e56af1a3" />

<img width="940" height="514" alt="ifconfig output showing attacker IP 192.168.100.78" src="https://github.com/user-attachments/assets/15046377-c986-4ba2-b9e9-74bff5b6ff2d" />

Next, I ran an Nmap ping scan (`nmap -sn 192.168.100.0/24`) to discover active hosts on the local subnet without probing ports, identifying the target VM at `192.168.100.77` (Oracle VirtualBox NIC `08:00:27:55:8E:05`).

<img width="850" height="78" alt="nmap -sn command" src="https://github.com/user-attachments/assets/8356abf6-6a00-40ef-bb40-13a2782b0c92" />
<img width="808" height="125" alt="nmap -sn discovered target 192.168.100.77" src="https://github.com/user-attachments/assets/f06d365a-691a-44b0-b699-4d07dc45cfdf" />

---

## 2. Port & Service Scanning

Running a default Nmap TCP scan (`nmap 192.168.100.77`) against the target identified three open ports: **21/tcp (ftp)**, **22/tcp (ssh)**, and **80/tcp (http)**.

<img width="867" height="341" alt="Nmap open ports 21, 22, and 80" src="https://github.com/user-attachments/assets/effd4ea3-1240-4c1e-85ee-e3529963dcc5" />

---

## 3. Web & FTP Enumeration

### Web Directory Brute-Forcing
Visiting `http://192.168.100.77/` showed a landing page ("BlueMoon:2021" / "Are You Ready To Play With Me .....!"). Inspecting the HTML source showed references to `.blue.jpg` and `.starts.jpeg` with no credentials or hidden paths in the markup.

<img width="940" height="485" alt="HTTP landing page on port 80" src="https://github.com/user-attachments/assets/df417eff-9e59-4f52-87b6-f8c2a54ffbc1" />
<img width="940" height="308" alt="HTML source code of landing page" src="https://github.com/user-attachments/assets/a1325ae6-7f6b-49cf-a687-140fd8f2bcfa" />

I first ran `gobuster` with `/usr/share/wordlists/dirb/common.txt`, which returned `index.html` (`200`) along with restricted/forbidden paths (`.hta`, `.htaccess`, `.htpasswd`, `server-status` with status `403`):

```bash
gobuster dir -u [http://192.168.100.77](http://192.168.100.77) -w /usr/share/wordlists/dirb/common.txt
```

<img width="940" height="636" alt="Gobuster scan with common.txt" src="https://github.com/user-attachments/assets/37a3589d-4ffa-477e-92a0-8c11a61e9c82" />

Because `common.txt` did not reveal a new path to explore, I ran `gobuster` with `/usr/share/wordlists/dirbuster/directory-list-2.3-medium.txt`, which discovered `hidden_text` (Status `200`, Size `1169`):

```bash
gobuster dir -u [http://192.168.100.77](http://192.168.100.77) -w /usr/share/wordlists/dirbuster/directory-list-2.3-medium.txt
```

<img width="940" height="491" alt="Gobuster scan discovering hidden_text" src="https://github.com/user-attachments/assets/92ae5286-3b73-4ef6-9b5b-2a76430d2ad3" />

### QR Code Decoding
Navigating to `http://192.168.100.77/hidden_text` displayed a maintenance notice ("Maintanance! Sorry For Delay. We Will Recover Soon.") with a `Thank You ...` link that revealed a QR code.

<img width="403" height="69" alt="Browser URL for hidden_text" src="https://github.com/user-attachments/assets/a43cbfa7-1ab3-41b0-be72-12df59de525c" />
<img width="940" height="231" alt="Maintenance page with Thank You link" src="https://github.com/user-attachments/assets/0b98b222-32f0-4b38-b7c7-b15aaa430eac" />
<img width="563" height="455" alt="QR code revealed after clicking Thank You" src="https://github.com/user-attachments/assets/8cd9eec3-d51e-4698-a24a-fdcb9faedd5f" />

Pasting the QR code into a QR decoder revealed an FTP script containing hardcoded FTP credentials (`userftp` / `ftpp@ssword`):

<img width="940" height="333" alt="Decoded QR code showing FTP script" src="https://github.com/user-attachments/assets/4c8694a0-3848-4045-bf42-8c1a82207760" />

```bash
#!/bin/bash
HOST=ip
USER=userftp
PASSWORD=ftpp@ssword
ftp -inv $HOST user $USER $PASSWORD
bye
EOF
```

### FTP Enumeration & File Retrieval
Using `ftp 192.168.100.77` with `userftp` and `ftpp@ssword`, I logged into the FTP server, listed files with `ls`, downloaded `information.txt` and `p_lists.txt` with `get`, and read `information.txt` (`cat information.txt`), which referenced user `robin` and noted a password list (`p_lists.txt`).

<img width="486" height="313" alt="FTP login as userftp" src="https://github.com/user-attachments/assets/c2b9f797-23b6-4166-9266-b2be59e9879a" />
<img width="908" height="158" alt="FTP directory listing showing information.txt and p_lists.txt" src="https://github.com/user-attachments/assets/1ced3cda-229e-4d4d-8974-59bc5ff68395" />
<img width="940" height="225" alt="Downloading information.txt and p_lists.txt via FTP" src="https://github.com/user-attachments/assets/e552ce86-b3a2-4ced-8fa9-67b4619be7ab" />
<img width="940" height="116" alt="Contents of information.txt mentioning robin" src="https://github.com/user-attachments/assets/aadb94ad-064f-4b27-a3a7-db64e5bf8891" />

---

## 4. Exploitation — Initial Access (`robin`)

With port 22 (SSH) open from the Nmap scan, I started `msfconsole` and searched for Metasploit's `ssh_login` scanner module (`auxiliary/scanner/ssh/ssh_login`).

<img width="878" height="125" alt="Launching msfconsole" src="https://github.com/user-attachments/assets/8ecc5034-0064-48b6-a542-c5416f5a9048" />
<img width="141" height="19" alt="Nmap port 22 ssh open reference" src="https://github.com/user-attachments/assets/c3c9f10a-1bb3-435d-8a4c-275a63459447" />
<img width="940" height="209" alt="Searching for ssh_login in Metasploit" src="https://github.com/user-attachments/assets/94e5fe89-645b-4ba7-94e1-7ad94286b661" />

I configured `RHOSTS` (`192.168.100.77`), `PASS_FILE` (`p_lists.txt`), and `USERNAME` (`robin`), then ran the module—successfully finding `robin`'s password (`k4rv3ndh4nh4ck3r`).

<img width="940" height="257" alt="Metasploit ssh_login finding robin credentials" src="https://github.com/user-attachments/assets/5bb1db0a-33cb-4512-9a25-f73013aa6013" />

I then connected via SSH as `robin@192.168.100.77`, listed `robin`'s home directory, and read `user1.txt` to capture the first flag (`Fl4g{u5er1r34ch3d5ucc355fully}`).

<img width="940" height="414" alt="SSH session logged in as robin" src="https://github.com/user-attachments/assets/689db421-4b60-4e31-916d-ee9380eb5000" />
<img width="586" height="184" alt="Reading user1.txt flag as robin" src="https://github.com/user-attachments/assets/418d207a-dd3c-4a46-9f66-4904c736df7c" />

---

## 5. Privilege Escalation (`robin` → `jerry` → `root`)

### Horizontal Privilege Escalation (`robin` → `jerry`)
Inside `robin`'s `project` directory, I found `feedback.sh`, which prompts for a name and feedback and executes `$feedback 2>/dev/null`. Checking `sudo -l` showed the `sudo` defaults for `robin`, and running `sudo -u jerry ./feedback.sh` executed the script as user `jerry`.

<img width="856" height="361" alt="Inspecting ~/project/feedback.sh" src="https://github.com/user-attachments/assets/4ba09ffe-6d97-4118-bcb1-90d6e71fb7e3" />
<img width="940" height="60" alt="sudo -l output for robin" src="https://github.com/user-attachments/assets/e76b8a6b-ec9d-400e-a121-38973d632e4d" />
<img width="691" height="34" alt="Running sudo -u jerry ./feedback.sh" src="https://github.com/user-attachments/assets/47b0fc26-8018-466c-8845-d04c4b76501a" />

Supplying `bash` for the feedback prompt spawned a shell running as `jerry`, allowing me to browse `/home/jerry` and read `user2.txt` to capture the second flag (`Fl4g{Y0ur34ch3du53r25uc355ful1y}`).

<img width="673" height="541" alt="Shell as jerry reading user2.txt" src="https://github.com/user-attachments/assets/12390c93-715c-4bc1-a371-745e58db7856" />

### Vertical Privilege Escalation (`jerry` → `root`)
Running `id` showed that `jerry` (`uid=1002`) is a member of the `docker` group (`114(docker)`). Using the GTFOBins Docker technique (`docker run -v /:/mnt --rm -it alpine chroot /mnt sh`), I mounted the host root filesystem at `/mnt` inside a container and ran `chroot /mnt sh` to get a `root` shell (`#`), confirmed with `whoami` (`root`).

<img width="844" height="97" alt="id output showing jerry in docker group" src="https://github.com/user-attachments/assets/13ad2c24-08f4-4d51-8dcc-2a0821c2fc30" />
<img width="940" height="144" alt="GTFOBins Docker mount and chroot command" src="https://github.com/user-attachments/assets/579d9a8f-ac72-4c1d-9863-03d4f5641242" />
<img width="688" height="84" alt="Executing Docker command and verifying root with whoami" src="https://github.com/user-attachments/assets/027d2a0a-c0dd-4e24-95d7-f0b4015ba926" />

Finally, I navigated to `/root` and read `root.txt` to capture the final root flag (`Fl4g{r00t-H4ckTh3P14n3t0nc34g41n}`).

<img width="940" height="487" alt="Reading /root/root.txt as root" src="https://github.com/user-attachments/assets/e1d85be8-49f6-4514-9e95-08b8c31560c7" />

---

## 6. Post-Exploitation & Attack Chain Summary

### Why Docker Group Membership Led to Root
* Membership in the `docker` group grants effective `root`-equivalent control over the host because the Docker daemon runs with root privileges.
* Mounting the host's `/` directory into a container via `-v /:/mnt` exposes the entire host filesystem inside the container.
* Running `chroot /mnt` shifts the root directory to the mounted host filesystem, giving a `root` shell (`#`) on the underlying host.

### Full Attack Chain
1. **Host Discovery:** Found target `192.168.100.77` using `nmap -sn 192.168.100.0/24` (after confirming attacker IP `192.168.100.78` with `ifconfig`).
2. **Port Scanning:** Identified open ports `21/tcp` (FTP), `22/tcp` (SSH), and `80/tcp` (HTTP) via `nmap 192.168.100.77`.
3. **Web & QR Enumeration:** Checked the web page and source, ran `gobuster` with `common.txt` then `directory-list-2.3-medium.txt` to find `/hidden_text`, and decoded the QR code to get FTP credentials (`userftp` / `ftpp@ssword`).
4. **FTP Enumeration:** Logged into FTP, listed and downloaded `information.txt` and `p_lists.txt`, and identified username `robin`.
5. **Initial Access:** Used Metasploit's `auxiliary/scanner/ssh/ssh_login` with `p_lists.txt` to compromise `robin`, connected via SSH, and read `user1.txt` (Flag 1).
6. **Horizontal Escalation:** Executed `./feedback.sh` as `jerry` (`sudo -u jerry ./feedback.sh`), spawned a shell as `jerry`, and read `/home/jerry/user2.txt` (Flag 2).
7. **Vertical Escalation:** Spotted `jerry` in the `docker` group (`id`), used `docker run -v /:/mnt --rm -it alpine chroot /mnt sh` to get `root`, and read `/root/root.txt` (Root Flag).
