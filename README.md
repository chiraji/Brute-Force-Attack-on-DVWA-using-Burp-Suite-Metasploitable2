


  <h1>🔐 Brute Force Attack on DVWA using Burp Suite | Metasploitable2</h1>
    
  <p>This project demonstrates how to perform a <strong>Brute Force Attack</strong> on the <a href="http://www.dvwa.co.uk/">Damn Vulnerable Web Application (DVWA)</a> running inside <strong>Metasploitable2</strong>, using <strong>Burp Suite Intruder</strong>. This is an <strong>educational cybersecurity lab exercise</strong> and must only be done in a controlled environment.</p>

  <div class="box">
        <h2>📌 Project Overview</h2>
        <ul>
            <li>Learn how brute force attacks work on login forms</li>
            <li>Understand intercepting/modifying HTTP requests with Burp Suite</li>
            <li>Identify valid credentials by analyzing HTTP response length</li>
        </ul>
    </div>

   <div class="box">
        <h2>🛠️ Lab Setup</h2>
        <h3>Requirements</h3>
        <ul>
            <li><strong>Kali Linux</strong> (Attacker machine)</li>
            <li><strong>Metasploitable2</strong> (Target machine)</li>
            <li><strong>DVWA</strong> installed and running on Metasploitable2</li>
            <li>Both VMs connected via <strong>Host-Only Network</strong></li>
        </ul>
    </div>

  <div class="box">
        <h2>🔄 Step-by-Step Process</h2>

   <h3>1️⃣ Network Setup</h3>
        <ol>
            <li>Start <strong>Kali Linux</strong> and <strong>Metasploitable2</strong>.</li>
            <li>Ensure both VMs have <strong>Host-Only Network</strong> enabled.</li>
            <li>Check connectivity:
                <pre>ping &lt;Kali-IP&gt;
ping &lt;Metasploitable2-IP&gt;</pre>
            </li>
        </ol>

   <h3>2️⃣ Access DVWA</h3>
        <ol>
            <li>On Kali, open a browser and visit:
                <pre>http://192.168.56.101</pre>

              
  <img width="1186" height="590" alt="image" src="https://github.com/user-attachments/assets/10a089a5-7996-4589-82f4-6ebf361fff5b" />

        
   </li>
            <li>Login with:
                <pre>Username: admin
                Password: password</pre>
                

  <img width="1003" height="759" alt="image" src="https://github.com/user-attachments/assets/830100e0-2952-4254-af8d-0dff26b14306" />

  </li>
            <li>Go to <strong>DVWA Security</strong> tab and set to <strong>Low</strong>.

  

            
  </li>

  
   <img width="470" height="231" alt="image" src="https://github.com/user-attachments/assets/4091eb20-42c1-4029-a8c6-036904fa64bb" />
        </ol>

   <h3>3️⃣ Intercept Login with Burp Suite</h3>
        <ol>
            <li>Open Burp Suite in Kali:
                <pre>burpsuite</pre>
            </li>
            <li>Enable <strong>Proxy</strong> and set browser proxy to <code>127.0.0.1:8080</code>.</li>
            <li>In DVWA, enter invalid credentials in Brute Force login form.</li>
            <li>Verify that Burp Suite captures the HTTP request in <strong>Proxy → HTTP history</strong>.</li>
            

  <img width="378" height="212" alt="image" src="https://github.com/user-attachments/assets/a2a9c83e-55f9-42c8-ad16-a5aeba9a07d3" />
  <img width="1043" height="547" alt="image" src="https://github.com/user-attachments/assets/afe148e5-1438-415c-bde6-e5a4bc0f3afa" />

        

  </ol>

  <h3>4️⃣ Send to Intruder</h3>
        <ol>
            <li>Right-click the captured request → <strong>Send to Intruder</strong>.</li>
            <li>In <strong>Positions</strong> tab, clear auto-selected fields and highlight <strong>username</strong> and <strong>password</strong> parameters.</li>
            <li>Change attack type to <strong>Cluster Bomb</strong>.</li>
        </ol>

   <h3>5️⃣ Configure Payloads</h3>
        <ul>
            <li>Payload set 1 → list of usernames</li>
            

  <img width="878" height="574" alt="image" src="https://github.com/user-attachments/assets/cafda403-20ae-4bfc-8c56-4c9c7d541e77" />

   <li>Payload set 2 → list of passwords</li>
   

  <img width="876" height="580" alt="image" src="https://github.com/user-attachments/assets/193b0adf-cd60-402c-9dd9-8df2227b5238" />

 </ul>

  <h3>6️⃣ Start the Attack</h3>
        <ol>
            <li>Click <strong>Start Attack</strong>.</li>
            <li>Check the <strong>Length</strong> column for anomalies — the different length usually indicates valid credentials.</li>
            

  <img width="1479" height="508" alt="image" src="https://github.com/user-attachments/assets/7de943ec-926a-423f-b539-fe6e5082bac6" />

  </ol>
    </div>

  <div class="box warning">
        <h2>⚠️ Disclaimer</h2>
        <p>This project is for <strong>educational purposes only</strong> in a controlled lab. Never perform brute force attacks on systems without explicit permission.</p>
    </div>

  <div class="box">
        <h2>📜 References</h2>
        <ul>
            <li><a href="https://github.com/digininja/DVWA">DVWA Official GitHub</a></li>
            <li><a href="https://sourceforge.net/projects/metasploitable/">Metasploitable2 Download</a></li>
            <li><a href="https://portswigger.net/burp/communitydownload">Burp Suite Community Edition</a></li>
        </ul>
    </div>


