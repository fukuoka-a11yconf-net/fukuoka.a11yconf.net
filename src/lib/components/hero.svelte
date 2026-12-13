<script>
</script>

<header>
	<span class="frame-corner frame-tl" aria-hidden="true"></span>
	<span class="frame-corner frame-tr" aria-hidden="true"></span>
	<span class="frame-corner frame-bl" aria-hidden="true"></span>
	<span class="frame-corner frame-br" aria-hidden="true"></span>
	<div class="box">
		<div class="body">
			<div class="title">
				<h1>
					<img
						src="/img/logo.svg"
						alt="アクセシビリティカンファレンス福岡"
						width="340"
						height="87"
					/>
				</h1>
				<p>2026年11月21日(土曜日)</p>
				<p class="venue">ONE FUKUOKA Conference Hall</p>
			</div>
			<hr />
			<div class="text" id="theme">
				<p class="em"><em>ワクワクをともに</em></p>
				<p>
					<span
						>2023年からの3年間、私たちは福岡からアクセシビリティの可能性を発信し続けてきました。</span
					>
					<span
						>2026年に私たちが目指すのは、誰もが心地よく、そして何より未来にワクワクするカンファレンスです。</span
					>
				</p>
				<p>
					<span>「ワクワクをともに」を合言葉に、正しさだけでなく、楽しさを。</span>
					<span
						>一人ひとりの「知りたい」「作りたい」「変えたい」という純粋な熱量やときめきを持ち寄り、ともに学び、響き合う。</span
					>
				</p>
				<p>
					<span
						>皆さんの参加やご支援が、このカンファレンスを、そして未来をさらに輝かせるエネルギーになります。</span
					>
				</p>
				<div class="end">
					<p>
						イベントは終了しました。多くのご参加ありがとうございました。<br
						/>アーカイブは後日、YouTubeチャンネルで公開予定です。
					</p>
				</div>
				<div class="archive">
					<a href="https://www.youtube.com/@fukuoka-a11yconf" target="_blank"
						>YouTubeチャンネル登録</a
					>
				</div>
			</div>
		</div>
	</div>
</header>

<style>
	header {
		--frame-yellow: #d6c565;
		--frame-red: #dd6b74;
		--frame-green: #8fae79;
		--frame-indigo: #535d9e;
		--frame-purple: #a675ab;
		--frame-thickness: clamp(0.75rem, 2.3vw, 2.75rem);
		--frame-arm: calc(var(--frame-thickness) * 6.9);
		position: relative;
		min-height: calc(var(--frame-arm) * 3.5);
		display: flex;
		flex-direction: column;
		justify-content: center;
		padding: 2rem;
		background: var(--color-bg-base);
	}

	.frame-corner {
		position: absolute;
		width: var(--frame-arm);
		height: var(--frame-arm);
		border: 0 solid transparent;
		pointer-events: none;
	}

	.frame-tl {
		top: 0;
		left: 0;
		border-top: var(--frame-thickness) solid var(--frame-yellow);
		border-left: var(--frame-thickness) solid var(--frame-red);
	}

	.frame-tr {
		top: 0;
		right: 0;
		border-top: var(--frame-thickness) solid var(--frame-green);
		border-right: var(--frame-thickness) solid var(--frame-red);
	}

	.frame-bl {
		bottom: 0;
		left: 0;
		border-bottom: var(--frame-thickness) solid var(--frame-green);
		border-left: var(--frame-thickness) solid var(--frame-indigo);
	}

	.frame-br {
		bottom: 0;
		right: 0;
		border-bottom: var(--frame-thickness) solid var(--frame-purple);
		border-right: var(--frame-thickness) solid var(--frame-yellow);
	}

	.box {
		background: var(--color-bg-base);
		border-radius: 3rem;
	}

	.body {
		display: grid;
		grid-template-columns: 1fr 1px 1fr;
		gap: 4rem;
		max-width: 120rem;
		padding-block: 8rem;
		padding-inline: 4rem;
		margin-inline: auto;
	}

	@media (max-width: 80rem) {
		header {
			padding: 5vw;
		}

		.body {
			grid-template-columns: 1fr;
			grid-template-rows: auto 1px auto;
			padding-block: 10vw;
			padding-inline: 10vw;
			gap: 10vw;
		}
	}

	.title {
		flex: 0 0 50%;
		display: flex;
		flex-direction: column;
		justify-content: center;
		align-items: center;
		gap: 1rem;
		line-height: 1;
		container: hero-header / inline-size;
	}

	h1 {
		align-self: stretch;
		margin: 0;
	}

	h1 img {
		display: block;
		width: 100%;
		height: auto;
	}

	.title p {
		margin: 0;
		font-size: 4rem;
		font-weight: bold;
	}

	@container hero-header (min-width: 0px) {
		.title p {
			font-size: 7.3cqw;
			font-family: var(--font-family-condensed);
		}

		.title .venue {
			font-size: 5.5cqw;
			white-space: nowrap;
		}
	}

	hr {
		flex: 0 0 1px;
		border: none;
		background-color: var(--color-border-primary);
		width: 1px;
		height: 100%;
		align-self: stretch;
		margin: 0;
	}

	.text {
		flex: 0 0 auto;
		container: hero-text / inline-size;
	}

	.text .em {
		line-height: inherit;
		font-size: 4rem;
		font-weight: 600;
		opacity: 0.9;
		margin-block: 0 2rem;
		line-height: 1;
	}

	@container hero-text (min-width: 0px) {
		.text .em {
			font-size: max(2rem, 12cqw);
		}
	}

	.text .em em {
		font-style: normal;
	}

	.text p {
		margin-block: 1rem;
		font-size: 1.5rem;
		line-height: 1.8;
	}

	@media (max-width: 40rem) {
		.text p {
			font-size: 1rem;
		}
	}

	.end,
	.archive {
		align-self: center;
		display: flex;
		justify-content: center;
		align-items: center;
		margin-block: 2rem 0;
	}

	.end {
		font-size: 1.5rem;
		line-height: 1;
		padding-inline: 1em;
		background-color: var(--color-bg-base);
		border: 1px dashed var(--color-border-primary);
	}

	.archive a {
		display: block;
		padding-block: 1em;
		padding-inline: 1.5em;
		color: inherit;
		font-size: 1.5rem;
		line-height: 1;
		background-color: var(--color-bg-base);
		border: 3px solid var(--color-border-primary);
		border-radius: 10rem;
	}

	.archive a:link {
		text-decoration: underline dashed;
		text-decoration-thickness: 1px;
		text-underline-offset: 0.4em;
		padding-block: 1em 1.25em;
	}

	@media (max-width: 40rem) {
		.archive a {
			font-size: 1rem;
		}
	}

	.archive a:link:hover {
		background-color: var(--color-link-hover-bg);
	}
</style>
