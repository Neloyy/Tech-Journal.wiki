<html>
<body>
<!--StartFragment--><html><head></head><body><h1>SYS265 - Git and Linux SSH Hardening</h1>
<h2>Overview</h2>
<p>In this lab I configured Git across multiple machines, managed a private GitHub repository, and hardened SSH access using RSA key-based authentication with a reusable bash script.</p>
<hr>
<h2>Environment</h2>

Hostname | IP
-- | --
docker01-jake | 10.0.5.151
web01-jake | 10.0.5.200
mgmt01-jake | 10.0.5.10
ad01-jake | 10.0.5.5


<hr>
<h2>Part 1: Git Setup</h2>
<h3>docker01</h3>
<p>Installed git and cloned my private GitHub repo:</p>
<pre><code class="language-bash">sudo apt install git -y
git clone https://github.com/Neloyy/Tech-Journal.git
</code></pre>
<p>Created a directory structure to organize configuration files:</p>
<pre><code>Tech-Journal/
└── SYS265/
    └── docker01/
        ├── 50-cloud-init.yaml  (from /etc/netplan/)
        ├── cloud.cfg           (from /etc/cloud/)
        ├── docker-compose.yml
        ├── docker.txt
        ├── hosts               (from /etc/hosts)
        └── README.md
</code></pre>
<p>Added the actual hostname to README.md using:</p>
<pre><code class="language-bash">echo $(hostname) &gt;&gt; README.md
</code></pre>
<blockquote>
<p>💡 Note: <code>echo $(hostname)</code> expands the hostname at runtime. Using <code>echo hostname</code> would literally write the word "hostname".</p>
</blockquote>
<h3>mgmt01 (Windows)</h3>
<p>Installed Git for Windows (64-bit) using defaults, then cloned the repo via Git Bash. GitHub no longer supports password authentication — a <strong>Personal Access Token (PAT)</strong> with <code>repo</code> scope is required instead of your GitHub password.</p>
<h3>Git pull</h3>
<p>After pushing from mgmt01, docker01's local repo was out of sync. Synced it with:</p>
<pre><code class="language-bash">git pull
</code></pre>
<hr>
<h2>Part 2: SSH Hardening</h2>
<h3>web01 Setup</h3>
<p>Installed git on web01 (Rocky 9.5) and cloned the repo:</p>
<pre><code class="language-bash">sudo dnf install git -y
git clone https://github.com/Neloyy/Tech-Journal.git
</code></pre>
<p>Created the linux directory structure:</p>
<pre><code class="language-bash">mkdir -p SYS265/linux/public-keys SYS265/linux/rocky9
</code></pre>
<h3>RSA Keypair</h3>
<p>Generated an RSA keypair on <strong>web01</strong> with no passphrase:</p>
<pre><code class="language-bash">ssh-keygen -t rsa -C "sys265"
cp ~/.ssh/id_rsa.pub ~/Tech-Journal/SYS265/linux/public-keys/
</code></pre>
<blockquote>
<p>⚠️ Only the <strong>public key</strong> (<code>id_rsa.pub</code>) goes in the repo. <strong>Never commit the private key</strong> (<code>id_rsa</code>).</p>
</blockquote>
<p>Committed and pushed the public key to GitHub so docker01 could pull it down and use it in the hardening script.</p>
<h3>secure-ssh.sh</h3>
<p>Created a hardening script on docker01 that automates the creation of a passwordless SSH user. The script takes a username as a parameter (<code>$1</code>):</p>
<pre><code class="language-bash">#!/bin/bash
#secure-ssh.sh
#author Neloyy
#creates a new ssh user using $1 parameter
#adds a public key from the local repo or curled from the remote repo
#removes roots ability to ssh in

sudo useradd -m -d /home/$1 -s /bin/bash $1
sudo mkdir /home/$1/.ssh
sudo chmod 700 /home/$1/.ssh
sudo cp /home/jake/Tech-Journal/SYS265/linux/public-keys/id_rsa.pub /home/$1/.ssh/authorized_keys
sudo chmod 600 /home/$1/.ssh/authorized_keys
sudo chown -R $1:$1 /home/$1/.ssh
sudo sed -i 's/PermitRootLogin yes/PermitRootLogin no/' /etc/ssh/sshd_config
sudo systemctl restart sshd
</code></pre>
<p>Run the script like:</p>
<pre><code class="language-bash">chmod +x secure-ssh.sh
sudo ./secure-ssh.sh sys265
</code></pre>
<h3>Testing</h3>
<p>After running the script on docker01, SSHed in from web01 without a password:</p>
<pre><code class="language-bash">ssh sys265@docker01-jake
</code></pre>
<hr>
<h2>Key Takeaways</h2>
<ul>
<li>GitHub requires a <strong>Personal Access Token (PAT)</strong> instead of a password for HTTPS git operations</li>
<li>SSH key-based auth requires the <strong>private key on the client</strong> (web01) and <strong>public key on the server</strong> (docker01)</li>
<li><code>authorized_keys</code> permissions must be exactly <code>600</code> or SSH will reject the key</li>
<li>Only ever commit <strong>public keys</strong> to a repository — private keys must stay on the machine that generated them</li>
<li>DNS short name resolution works when your machine points to a DNS server that has the forward lookup zone configured (AD DNS in this case)</li>
</ul></body></html><!--EndFragment-->
</body>
</html>