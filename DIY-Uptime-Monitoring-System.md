<h2>DIY Uptime Monitoring System</h2>

[www.baretime.co](https://bareuptime.co/)

<p>Why are synthetic monitoring tools so ridiculously priced?</p>

<p>
All we really need is a system that does two things:
</p>

<ol>
<li>Is my website up?</li>
<li>Can it notify me immediately - on Android, iOS, Discord, Slack, or email?</li>
</ol>

<p>That’s it.</p>

<p>
We don’t need fancy dashboards. We don’t need animated graphs.
We just want to know when things break — immediately.
</p>

<p>
Most tools out there gate even this behind $10+/month paywalls.
<ul>
<li>Critical push notifications? <i>Premium.</i></li>
<li>Webhooks? <i>Premium.</i></li>
</ul>
</p>

<p>
Half the features you'd expect as basic are locked unless you pay up.
For something that costs less than cents to run, it's absurd.
</p>

<hr>

<h3>1. <strong>Overview</strong></h3>
<ul>
<li>
<p><b>Purpose</b>: Replace overpriced uptime tools with a self-hosted, scalable system.</p>
</li>
<li>
<p><b>Goal</b>: Send real-time alerts via Slack, Discord, Teams, and mobile push and webhook.</p>
</li>
</ul>
<hr>

<h3>2. <strong>Results</strong></h3>
<ul>
<li><p>No support for SMS and Call Notifications — yet.</p></li>
<li><p>No dashboards. Just a UI to update your profile and add health check endpoints.</p></li>
<li><p>Expected Pricing: <b>$6 per year</b> instead of $10 per month. Why? Check below.</p></li>
</ul>
<hr>

<h3>3. <strong>Why it's priced at $6/year</strong></h3>

<p>This isn’t VC-backed bloatware. It's a minimal service with just enough reliability and scale to serve 10,000+ users without wasting infrastructure.</p>

<p>Every part of this system is self-hosted to stay cost-efficient, scalable, and under control. No managed services, no vendor lock-in. Just bare compute, memory, and clean code.</p>
<table border="1" cellpadding="8" cellspacing="0">
<thead>
<tr>
<th>Component</th>
<th>Quantity</th>
<th>Specs</th>
<th>Provider</th>
<th>Monthly Cost</th>
</tr>
</thead>
<tbody>
<tr>
<td>API + Config DB</td>
<td>1</td>
<td>2 vCPU, 4 GB RAM</td>
<td>Hetzner VPS</td>
<td>$5.00</td>
</tr>
<tr>
<td>Redis + Internal Queue</td>
<td>1</td>
<td>2 vCPU, 4 GB RAM</td>
<td>Hetzner VPS</td>
<td>$5.00</td>
</tr>
<tr>
<td>Worker Pools (Global)</td>
<td>8</td>
<td>4 vCPU, 8 GB RAM</td>
<td>Hetzner VPS distributed globally</td>
<td>$92.00</td>
</tr>
<tr>
<td>Monitoring & Logs (Optional)</td>
<td>1</td>
<td>2 vCPU, 4 GB RAM</td>
<td>Hetzner VPS</td>
<td>$5.00</td>
</tr>
<tr>
<td>DNS + SSL</td>
<td>1 domain</td>
<td>Certbot + Namecheap domain</td>
<td>Self-managed</td>
<td>$1.00</td>
</tr>
<tr>
<td>Backups (DB, Queue, Logs)</td>
<td>~50–100 GB</td>
<td>Backblaze B2 or Bunny CDN</td>
<td>Cloud Storage</td>
<td>$2.00</td>
</tr>
<tr>
<td>Email Alerts (SMTP Infra)</td>
<td>Transactional</td>
<td>~5K–10K emails/month</td>
<td>SendGrid / Postmark</td>
<td>$5.00</td>
</tr>
<tr>
<td><b>Subtotal: Infra + Ops</b></td>
<td colspan="3"></td>
<td><b>$115.00</b></td>
</tr>

<tr>
<td>Apple Developer Program</td>
<td>1</td>
<td>$99/year</td>
<td>Apple</td>
<td>$8.25</td>
</tr>
<tr>
<td>Google Play Dev Account</td>
<td>One-time</td>
<td>$25 (absorbed)</td>
<td>Google</td>
<td>$0.00</td>
</tr>
<tr>
<td>Payment Gateway Fees</td>
<td>Stripe</td>
<td>~2.9% + $0.30 per transaction</td>
<td>Stripe/PayPal</td>
<td>~$25.00</td>
</tr>
<tr>
<td>Estimated Taxes</td>
<td>~15% of gross</td>
<td>Infra, income, processing taxes</td>
<td>Govt. + SaaS locality</td>
<td>$17.50</td>
</tr>
<tr>
<td><b>Subtotal: Overhead</b></td>
<td colspan="3"></td>
<td><b>$50.75</b></td>
</tr>

<tr>
<td><b>Total Monthly Cost</b></td>
<td colspan="3"></td>
<td><b>$165.75</b></td>
</tr>
</tbody>
</table>

<p>Serving 10,000 users at this cost means ~$0.0165 per user/month. Rounding to <b>$6/year</b> includes some buffer for unexpected load + failed payments + refunds + my maintenance time - while keeping it radically more affordable than the industry average of $10/month per user.</p>

<hr>

<h3>4. <strong>Closing Thoughts</strong></h3>
<ul>
<li><p>Ridiculously cheap pricing only to accommodate server cost and my maintenance effort.</p></li>
<li><p>My cost will only come down if there are a huge number of signups.</p></li>
<li><p>With a weekend of code, I will complete this.</p></li>
<li><p>To start this, I will use upstash + supabase + to keep the price minimum. Only after 500 Signups, I will start using managed DB instances.</p></li>
</ul>

