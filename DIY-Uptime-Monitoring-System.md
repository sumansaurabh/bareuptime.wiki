<h2> DIY Uptime Monitoring System</h2>

Why are synthetic monitoring tools so ridiculously priced?

All we really need is a system that does two things:

1. Is my website up?
2. Can it notify me immediately - on Android, iOS, Discord, Slack, or email - when it’s not?

That’s it.
We don’t need fancy dashboards. We don’t need animated graphs.
We just want to know when things break — immediately.


Most tools out there gate even this behind \$10+/month paywalls. 
* Critical push notifications? Premium.
* Webhooks? Premium. 

Half the features you'd expect as basic are locked unless you pay up. For something that costs less than cents to run, it's absurd.
<hr>
<h3>1. <strong>Overview</strong></h3>
<ul>
<li>
<p>Purpose: Replace overpriced uptime tools with a self-hosted, scalable system.</p>
</li>
<li>
<p>Goal: Monitor 50,000+ endpoints, send real-time alerts via Slack, Discord, Teams, and mobile push and webhook.</p>
</li>
<li>
<p>My Budget: ~$80–100/month to run the servers.</p> 
</li>
</ul>
<hr>
<h3>2. <strong>Architecture Summary</strong></h3>

Component | Tech Used | Purpose
-- | -- | --
API Server | Go (or FastAPI) | Endpoint registration, user config
Job Scheduler | Redis (ZSET/Stream) | Schedule and manage health checks
Worker Pool | Go routines | Execute HTTP checks asynchronously
DB | Postgres | Store endpoint configs, users
Alerts | Firebase, APNs, Webhooks | Push/Slack/Discord/Teams alerts
Monitoring | Optional: Grafana + Prometheus | System health & metrics


<ol start="5">
<li>
<p><strong>Results</strong></p>
<ul>
<li>
<p>Handles 50K endpoints</p>
</li>
<li>
<p>Scalable</p>
</li>
<li>
<p>I own the pipeline</p>
</li>
<li>
<p>No vendor lock-in</p>
</li>
<li>
<p>No support for SMS and Call Notifcations</p>
</li>
<li>
<p>No Dashboards. Just a UI to update the profile and add Healthcheck endpoints</p>
</li>

</ul>
</li>
<li>
<p><strong>Closing Thoughts</strong></p>
<ul>
<li>
<p>You only need to pay 6$ per year and not 10$ per month.</p>
</li>
<li>
<p>My cost will only come down if there are huge number SignUps.</p>
</li>
<li>
<p>With 3 VPS boxes and a weekend of code, I will complete this.</p>
</li>
</ul>
</li>
</ol>