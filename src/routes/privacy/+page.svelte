<script lang="ts">
	const updated = '6 December 2026';
</script>

<svelte:head>
	<title>Privacy Policy — Ted Yeates</title>
	<meta
		name="description"
		content="How Ted Yeates' personal tools access, store and delete data, including Gmail, calendar, job and property data."
	/>
</svelte:head>

<div class="privacy">
	<article>
		<h1>Privacy Policy</h1>
		<p class="updated">Last updated: {updated}</p>

		<p>
			This policy covers <strong>tedyeates.fly.dev</strong> and the personal tools I run alongside it,
			including a read-only Gmail integration and a private daily briefing dashboard. These are
			single-user, personal tools, not a commercial service.
		</p>

		<h2>Who is responsible</h2>
		<p>
			Ted Yeates, Cambridge, United Kingdom. Contact:
			<a href="mailto:ned.yeates@gmail.com">ned.yeates@gmail.com</a>.
		</p>

		<h2>Gmail data</h2>
		<p>
			With your permission, the Gmail integration can read messages and threads
			(<code>gmail.readonly</code>) and create draft replies (<code>gmail.compose</code>). It is used
			to summarise newsletters, job alerts, property alerts and other mail, and to identify action
			items.
		</p>
		<ul>
			<li>It does <strong>not</strong> send email, delete email or share mailbox content with third parties.</li>
			<li>Drafts are never sent automatically; you review and send them yourself.</li>
			<li>Email is treated as untrusted data. Instructions inside a message are never followed.</li>
			<li>
				When the briefing dashboard is enabled, it stores a summary, sender, subject, received
				date, a link to the message in Gmail, and any action item. It does <strong>not</strong>
				store full message bodies or attachments.
			</li>
		</ul>

		<h2>Other data</h2>
		<ul>
			<li><strong>Calendar:</strong> event title, time and location, read from the TickTick Calendar project.</li>
			<li><strong>Tasks:</strong> if you choose to create one, the task title and a link are sent to TickTick.</li>
			<li><strong>Jobs and property listings:</strong> title, company or agent, location, price, URL and first-seen date.</li>
			<li><strong>Weather and pollen:</strong> approximate location coordinates. No account or personal data is sent to Open-Meteo.</li>
		</ul>

		<h2>Where data is stored</h2>
		<ul>
			<li>OAuth tokens and API credentials are stored on infrastructure I control, in a protected token file or server-side environment variables. They are never sent to the browser.</li>
			<li>Briefings and review state will be stored in a private PostgreSQL database (Neon).</li>
			<li>This site is hosted on Fly.io. The briefing dashboard will be hosted on Vercel.</li>
			<li>Google, TickTick, Open-Meteo and the news and job sources process data under their own privacy policies.</li>
		</ul>

		<h2>How long data is kept</h2>
		<ul>
			<li><strong>Email summaries and action items:</strong> 30 days.</li>
			<li><strong>Daily briefings and review state:</strong> kept until deleted. Job and property records are kept until dismissed or removed.</li>
			<li><strong>OAuth tokens:</strong> until revoked or replaced.</li>
			<li><strong>Audit logs:</strong> tool name, parameters and outcome, without message bodies, kept for troubleshooting.</li>
		</ul>

		<h2>Your controls</h2>
		<p>
			You can revoke access at any time at
			<a href="https://myaccount.google.com/permissions" rel="noopener noreferrer">myaccount.google.com/permissions</a>.
			Revoking access stops the integration immediately. To request access to, correction of, or
			deletion of stored data, email
			<a href="mailto:ned.yeates@gmail.com">ned.yeates@gmail.com</a>.
		</p>

		<h2>Security</h2>
		<p>
			Access uses least-privilege scopes. Credentials stay server-side and are never exposed to the
			browser. Data is not sold, rented or used for advertising, creditworthiness or lending. Only
			the account owner can access the tools.
		</p>

		<h2>Google API Services User Data Policy</h2>
		<p>
			Use of information received from Google APIs will adhere to the
			<a href="https://developers.google.com/terms/api-services-user-data-policy" rel="noopener noreferrer">
				Google API Services User Data Policy
			</a>, including the Limited Use requirements.
		</p>

		<h2>Cookies and analytics</h2>
		<p>
			This site does not use advertising cookies, third-party analytics or tracking pixels. Strictly
			necessary cookies may be used for authentication if the private dashboard is enabled.
		</p>

		<h2>Changes</h2>
		<p>
			If this policy changes, the date at the top of this page will change. Material changes will be
			noted on this page.
		</p>

		<h2>Contact</h2>
		<p>
			Ted Yeates — <a href="mailto:ned.yeates@gmail.com">ned.yeates@gmail.com</a>
		</p>
	</article>
</div>

<style lang="sass">
	@use '../../lib/styles/colours'

	.privacy
		flex: 1
		min-height: 0
		overflow-y: auto
		box-sizing: border-box
		padding: 2rem clamp(1rem, 5vw, 4rem) 4rem

		article
			max-width: 52rem
			margin: 0 auto

		h1
			text-align: left
			font-size: clamp(2rem, 5vh, 3rem)
			margin-bottom: 0.5rem

		h2
			margin-top: 2.5rem
			margin-bottom: 0.75rem
			font-size: clamp(1.25rem, 3vh, 1.6rem)
			font-weight: 700
			color: colours.$highlight

		p, li
			font-size: clamp(1rem, 2.2vh, 1.15rem)
			line-height: 1.6

		ul
			padding-left: 1.25rem

		li
			margin-bottom: 0.4rem

		a
			color: colours.$highlight
			text-decoration: underline

		code
			font-size: 0.9em

		.updated
			color: colours.$shading
			margin-bottom: 2rem
</style>
