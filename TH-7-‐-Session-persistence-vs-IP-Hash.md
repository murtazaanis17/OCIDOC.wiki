<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Session Persistence vs IP Hash</h1><h2>1. Overview</h2><p>When an application is deployed behind an OCI Load Balancer with multiple backend servers, requests from the same client can be distributed across different backends.</p><p>For applications that require requests from a client to remain associated with the same backend, <strong>Session Persistence</strong> or <strong>IP Hash</strong> can be used.</p><pre><code class="language-text">                         OCI Load Balancer
                                |
                 +--------------+--------------+
                 |              |              |
                 v              v              v
             Backend-1      Backend-2      Backend-3
</code></pre><hr><h1>2. Session Persistence</h1><p>Session Persistence, also called <strong>session stickiness</strong>, uses a cookie to maintain the association between a client and a backend server.</p><p>OCI supports:</p><ul><li><p>Application Cookie Persistence</p></li><li><p>Load Balancer Cookie Persistence</p></li></ul><h3>How it works</h3><pre><code class="language-text">Client
   |
   | Request
   v
OCI Load Balancer
   |
   v
Backend-1
   |
   | Response + Cookie
   v
Client
   |
   | Subsequent request with same cookie
   v
OCI Load Balancer
   |
   v
Backend-1
</code></pre><p>The cookie allows the Load Balancer to identify the existing session and send subsequent requests to the associated backend.</p><h3>Application Cookie Persistence</h3><p>The application creates the cookie.</p><pre><code class="language-text">Application
     |
     | Set-Cookie
     v
   Client
</code></pre><h3>Load Balancer Cookie Persistence</h3><p>The OCI Load Balancer creates and manages the persistence cookie.</p><pre><code class="language-text">Client ---&gt; OCI Load Balancer ---&gt; Backend
                   |
                   | Persistence Cookie
                   v
                 Client
</code></pre><hr><h1>3. IP Hash</h1><p><strong>IP Hash</strong> is a load balancing policy that uses the client's source IP address to determine the backend server.</p><pre><code class="language-text">Client
10.0.1.50
   |
   v
+-------------------+
| OCI Load Balancer |
|     IP Hash       |
+-------------------+
          |
          v
      Backend-2
</code></pre><p>Subsequent requests from the same source IP are normally directed to the same backend while that backend remains available.</p><pre><code class="language-text">10.0.1.50 ---&gt; Load Balancer ---&gt; Backend-2
10.0.1.50 ---&gt; Load Balancer ---&gt; Backend-2
10.0.1.50 ---&gt; Load Balancer ---&gt; Backend-2
</code></pre><p>IP Hash does not require a session cookie.</p><hr><h1>4. Session Persistence vs IP Hash</h1>

<img width="753" height="349" alt="image" src="https://github.com/user-attachments/assets/203c7ae3-1da3-4c31-a588-59421abd4f99" />


<hr><h1>5. Important IP Hash Consideration</h1><p>Multiple users may access an application through the same NAT gateway or proxy.</p><pre><code class="language-text">Client-A ----\
Client-B -----+----&gt; NAT/Proxy ----&gt; 203.0.113.10
Client-C ----/              |
                            v
                     OCI Load Balancer
                            |
                            v
                        Backend-1
</code></pre><p>The Load Balancer may see all three users as coming from the same source IP.</p><p>Therefore, IP Hash may direct all of them to the same backend, potentially causing uneven traffic distribution.</p><hr><h1>6. Practical Example</h1><h3>Without Affinity</h3><pre><code class="language-text">Request 1 ---&gt; Backend-1
Request 2 ---&gt; Backend-2
Request 3 ---&gt; Backend-3
</code></pre><h3>With Session Persistence</h3><pre><code class="language-text">Client + Cookie ---&gt; Backend-1
Client + Cookie ---&gt; Backend-1
Client + Cookie ---&gt; Backend-1
</code></pre><h3>With IP Hash</h3><pre><code class="language-text">Client IP: 10.0.1.50

10.0.1.50 ---&gt; Backend-2
10.0.1.50 ---&gt; Backend-2
10.0.1.50 ---&gt; Backend-2
</code></pre><hr><h1>7. Key Takeaway</h1><p>The main difference is the mechanism used to maintain backend affinity:</p><pre><code class="language-text">Session Persistence
        |
        v
   Cookie-based
        |
        v
Client Session ---&gt; Backend


IP Hash
   |
   v
Source IP-based
   |
   v
Client IP ---&gt; Backend
</code></pre><p><strong>Session Persistence</strong> is based on a session cookie, while <strong>IP Hash</strong> is based on the client's source IP address.</p><p>In OCI, Session Persistence is configured at the <strong>backend set</strong>, while IP Hash is configured as a <strong>load balancing policy</strong>.</p></body></html><!--EndFragment-->
</body>
</html>