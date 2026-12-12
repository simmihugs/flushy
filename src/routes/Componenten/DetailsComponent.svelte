<script lang="ts">
	import { CopyIcon, XIcon } from '@lucide/svelte';
	import { formatTime, highlightXml } from '../Helper/helper';
	let { event, unSelect } = $props();
</script>

<div class="details-card">
	<div class="heading">
		<div class="text">
			<h2>Details</h2>
		</div>
		<div class="icon icon-btn" title="close details">
			<XIcon size={20} onclick={unSelect} />
		</div>
	</div>

	<div class="meta-info">
		<p><strong>ID:</strong> {event.eventId}</p>
		<p><strong>Titel:</strong> {event.title}</p>
		<p><strong>Start:</strong> {formatTime(event.startTime)}</p>
		<p><strong>Ende:</strong> {formatTime(event.endTime)}</p>
	</div>

	<div class="heading">
		<div class="text">
			<h3>XML Source</h3>
		</div>
		<div class="icon copy-icon-btn" title="copy src">
			<CopyIcon size={20} />
		</div>
	</div>
	<pre class="xml-container">
		<code>
			{#await highlightXml(event.xmlString)}
				Formatting...
			{:then highlighted}
				{@html highlighted}
			{:catch error}
				Formatierungsfehler
			{/await}
		</code>
	</pre>
</div>

<style>
	.heading {
		display: flex;
		align-items: center;
		border-radius: 5px;
		border: 1px solid var(--mode-inactive-border);

		.text {
			width: 100%;
			margin-left: 10px;
		}

		.icon {
			padding-right: 10px;
		}

		.icon-btn:hover {
			color: tomato;
		}

		.copy-icon-btn:hover {
			color: var(--theme-switch-border-hover);
		}
	}

	.details-card {
		padding: 5px;
		color: var(--details-card-color);
		height: 100%;
		overflow-y: auto;
	}

	.meta-info {
		font-size: 0.9em;
		line-height: 1;
		margin: 0 0 0 10px;
	}

	.xml-container {
		background-color: var(--xml-container-background);
		padding: 12px;
		border-radius: 6px;
		font-family: 'Courier New', Courier, monospace;
		font-size: 10px !important;
		line-height: 1.2;
		margin: 0;
		margin-top: 5px;
		text-align: left;
		box-sizing: border-box;

		white-space: pre;
		overflow-x: auto;
	}

	:global(.xml-bracket) {
		color: var(--xml-bracket);
		font-weight: normal;
	}

	:global(.xml-tag) {
		color: var(--xml-tag);
		font-weight: bold;
	}

	:global(.xml-attr) {
		color: var(--xml-attr);
	}

	:global(.xml-string) {
		color: var(--xml-string);
	}

	:global(.xml-comment) {
		color: #64748b;
		font-style: italic;
	}
</style>
