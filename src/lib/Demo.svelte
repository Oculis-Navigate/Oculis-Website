<script lang="ts">
    import SectionMarker from "./SectionMarker.svelte";

    const appFeatures = [
        "Compare routes by walking time and transfers",
        "Check platforms, stops and station exits",
        "Hear arriving bus numbers with the camera scanner",
    ];

    const wearableFeatures = [
        "A camera in the frame to read bus numbers",
        "Audio and vibration alerts",
        "Image processing on the glasses for privacy",
    ];
</script>

<section
    class="product-section"
    id="product"
    data-preview="product"
    aria-labelledby="product-heading"
>
    <div class="page-shell product-inner">
        <SectionMarker number={1} label="How it works" />

        <h2 id="product-heading" class="sr-only">Oculis for iPhone and smart glasses</h2>

        <div class="product-options" role="group" aria-label="Ways to use Oculis">
            <article
                class="product-option app-option"
                aria-labelledby="app-option-heading"
            >
                <header class="option-meta">
                    <span>01 / Oculis for iPhone</span>
                    <strong>Free</strong>
                </header>

                <div class="option-copy">
                    <p class="option-type">Available now</p>
                    <h3 id="app-option-heading">
                        Follow your route step by step.
                    </h3>
                    <p>
                        With VoiceOver, you can hear where to get off, which
                        station exit to take and how far you’ll need to walk.
                        If you’re unsure along the way, you can check the next
                        step yourself.
                    </p>
                </div>

                <ul class="option-features">
                    {#each appFeatures as feature}
                        <li>{feature}</li>
                    {/each}
                </ul>

                <div
                    class="app-product-visual"
                    role="img"
                    aria-label="Oculis iPhone app showing live public transport arrival times and accessibility information"
                >
                    <div class="transport-lines">
                        <span>Journey</span>
                        <i></i><i></i><i></i><i></i>
                        <span>Access</span>
                    </div>
                    <div class="option-phone">
                        <span class="phone-earpiece"></span>
                        <span class="phone-button phone-button-volume"></span>
                        <span class="phone-button phone-button-power"></span>
                        <div class="phone-screen">
                            <img
                                src="/app-image.jpeg"
                                alt=""
                                width="738"
                                height="1600"
                                loading="lazy"
                            />
                        </div>
                    </div>
                </div>

                <a
                    class="option-action"
                    href="https://apps.apple.com/app/oculis-vision/id6759597502"
                    target="_blank"
                    rel="noopener noreferrer"
                    aria-label="Download free on iOS (opens in a new tab)"
                >
                    <span>Download free on iOS</span>
                    <span aria-hidden="true">↗</span>
                </a>
            </article>

            <article
                class="product-option wearable-option"
                aria-labelledby="wearable-option-heading"
            >
                <header class="option-meta">
                    <span>02 / Oculis smart glasses</span>
                    <strong>In testing</strong>
                </header>

                <div class="option-copy">
                    <p class="option-type">Pilot programme</p>
                    <h3 id="wearable-option-heading">
                        Keep your hands free.
                    </h3>
                    <p>
                        If you’re holding a cane or carrying groceries, you can
                        leave your phone in your pocket. We’re testing how the
                        glasses can give you directions through sound and vibration.
                    </p>
                </div>

                <ul class="option-features">
                    {#each wearableFeatures as feature}
                        <li>{feature}</li>
                    {/each}
                </ul>

                <div
                    class="wearable-product-visual"
                    role="img"
                    aria-label="Oculis smart glasses with a camera in the frame"
                >
                    <span class="wearable-signal signal-one"></span>
                    <span class="wearable-signal signal-two"></span>
                    <img
                        src="/hardware/smart-glasses.webp"
                        alt=""
                        width="1200"
                        height="600"
                        loading="lazy"
                    />
                    <span class="hands-free-note">Hands-free / private / tactile</span>
                </div>

                <a class="option-action option-action-primary" href="#early-access">
                    <span>Join the glasses pilot</span>
                    <span aria-hidden="true">→</span>
                </a>
            </article>
        </div>

        <p class="product-bridge">
            <span class="braille-bridge" aria-hidden="true"></span>
            Asking someone for help should be a choice.
        </p>
    </div>
</section>

<style>
    .product-section {
        padding: 122px 0 132px;
        border-bottom: 2px solid var(--ink);
        color: var(--ink);
        background: var(--paper);
    }

    .product-inner {
        min-width: 0;
    }

    .product-options {
        display: grid;
        margin-top: 36px;
        border-top: 2px solid var(--ink);
        border-left: 2px solid var(--ink);
        grid-template-columns: repeat(2, minmax(0, 1fr));
    }

    .product-option {
        position: relative;
        display: flex;
        min-width: 0;
        min-height: 890px;
        overflow: hidden;
        padding: 30px;
        border-right: 2px solid var(--ink);
        border-bottom: 2px solid var(--ink);
        color: var(--ink);
        background: var(--paper);
        flex-direction: column;
    }

    .option-meta,
    .option-type,
    .hands-free-note,
    .product-bridge,
    .transport-lines {
        font-family: "SFMono-Regular", Consolas, "Liberation Mono", monospace;
    }

    .option-meta {
        display: flex;
        align-items: center;
        justify-content: space-between;
        gap: 20px;
        padding-bottom: 22px;
        border-bottom: 1px solid var(--ink);
        font-size: 0.66rem;
        font-weight: 700;
        letter-spacing: 0.065em;
        line-height: 1.35;
        text-transform: uppercase;
    }

    .option-meta strong {
        flex: 0 0 auto;
        padding: 7px 9px;
        color: var(--white);
        background: var(--ink);
        font-size: 0.61rem;
        text-align: right;
    }

    .option-copy {
        padding: 36px 0 30px;
    }

    .option-type {
        margin: 0 0 16px;
        font-size: 0.66rem;
        font-weight: 700;
        letter-spacing: 0.08em;
        text-transform: uppercase;
    }

    .option-copy h3 {
        max-width: 620px;
        margin: 0;
        font-size: clamp(2.6rem, 3.8vw, 4.1rem);
        font-weight: 800;
        letter-spacing: -0.066em;
        line-height: 0.95;
    }

    .app-option .option-copy h3 {
        font-size: clamp(2.4rem, 3.35vw, 3.6rem);
    }

    .option-copy > p:last-child {
        max-width: 550px;
        margin: 23px 0 0;
        color: var(--grey);
        font-size: 0.94rem;
        line-height: 1.62;
    }

    .option-features {
        margin: 0;
        padding: 0;
        border-top: 1px solid var(--ink);
        list-style: none;
    }

    .option-features li {
        position: relative;
        min-height: 47px;
        padding: 15px 8px 15px 28px;
        border-bottom: 1px solid var(--ink);
        font-size: 0.81rem;
        line-height: 1.35;
    }

    .option-features li::before {
        position: absolute;
        top: 50%;
        left: 7px;
        width: 7px;
        height: 7px;
        border-radius: 50%;
        background: var(--ink);
        content: "";
        transform: translateY(-50%);
    }

    .app-product-visual,
    .wearable-product-visual {
        position: relative;
        display: flex;
        min-height: 320px;
        align-items: center;
        justify-content: center;
        margin-top: auto;
        overflow: hidden;
    }

    .app-product-visual {
        min-height: 660px;
        justify-content: center;
        padding: 58px 0 28px;
    }

    .option-phone {
        position: relative;
        z-index: 3;
        width: min(64%, 290px);
        padding: 13px 9px 15px;
        border: 3px solid var(--ink);
        border-radius: 34px;
        background: #deddd7;
        box-shadow: 10px 10px 0 #bdbdb8;
        transform: rotate(0.6deg);
    }

    .phone-screen {
        overflow: hidden;
        border: 2px solid var(--ink);
        border-radius: 24px;
        background: var(--ink);
    }

    .phone-screen img {
        display: block;
        width: 100%;
        height: auto;
    }

    .phone-earpiece {
        position: absolute;
        z-index: 4;
        top: 7px;
        left: 50%;
        width: 38px;
        height: 5px;
        border: 1px solid var(--ink);
        border-radius: 5px;
        background: var(--ink);
        transform: translateX(-50%);
    }

    .phone-button {
        position: absolute;
        width: 4px;
        border: 2px solid var(--ink);
        background: #deddd7;
    }

    .phone-button-volume {
        top: 92px;
        left: -7px;
        height: 54px;
        border-radius: 3px 0 0 3px;
    }

    .phone-button-power {
        top: 122px;
        right: -7px;
        height: 66px;
        border-radius: 0 3px 3px 0;
    }

    .transport-lines {
        position: absolute;
        top: 29px;
        left: 0;
        display: grid;
        align-items: center;
        gap: 9px;
        color: var(--ink);
        font-size: 0.57rem;
        font-weight: 700;
        grid-template-columns: auto repeat(4, 7px) auto;
        letter-spacing: 0.05em;
        text-transform: uppercase;
    }

    .transport-lines::before {
        position: absolute;
        z-index: -1;
        right: 42px;
        left: 48px;
        height: 1px;
        background: var(--ink);
        content: "";
    }

    .transport-lines i {
        width: 7px;
        height: 7px;
        border: 1px solid var(--ink);
        border-radius: 50%;
        background: var(--paper);
    }

    .transport-lines i:nth-of-type(2),
    .transport-lines i:nth-of-type(4) {
        background: var(--ink);
    }

    .wearable-product-visual {
        min-height: 660px;
    }

    .wearable-product-visual img {
        position: relative;
        z-index: 2;
        display: block;
        width: min(94%, 540px);
        height: auto;
        filter: grayscale(1) contrast(1.06) drop-shadow(0 18px 16px rgb(0 0 0 / 15%));
        transform: rotate(-4deg);
    }

    .wearable-signal {
        position: absolute;
        border: 1px solid var(--ink);
        border-radius: 50%;
    }

    .signal-one {
        width: 320px;
        height: 320px;
    }

    .signal-two {
        width: 440px;
        height: 440px;
        border-style: dashed;
    }

    .hands-free-note {
        position: absolute;
        z-index: 3;
        right: 18px;
        bottom: 26px;
        padding: 7px 9px;
        border: 1px solid var(--ink);
        background: var(--paper);
        font-size: 0.58rem;
        font-weight: 700;
        letter-spacing: 0.06em;
        text-transform: uppercase;
    }

    .option-action {
        display: flex;
        min-height: 60px;
        align-items: center;
        justify-content: space-between;
        gap: 24px;
        margin: 0 -30px -30px;
        padding: 0 30px;
        border-top: 2px solid var(--ink);
        color: var(--ink);
        background: var(--paper);
        font-size: 0.85rem;
        font-weight: 800;
        text-decoration: none;
        transition: color 150ms ease-out, background-color 150ms ease-out;
    }

    .option-action > span:last-child {
        flex: 0 0 auto;
        font-size: 1.15rem;
        transition: transform 150ms ease-out;
    }

    .option-action:hover,
    .option-action:focus-visible,
    .option-action-primary {
        color: var(--white);
        background: var(--ink);
    }

    .option-action-primary:hover,
    .option-action-primary:focus-visible {
        color: var(--ink);
        background: var(--white);
    }

    .option-action:hover > span:last-child,
    .option-action:focus-visible > span:last-child {
        transform: translateX(4px);
    }

    .option-action:focus-visible {
        position: relative;
        z-index: 4;
        outline: 3px solid var(--ink);
        outline-offset: -5px;
    }

    .product-bridge {
        display: flex;
        max-width: 690px;
        align-items: center;
        gap: 18px;
        margin: 30px 0 0 auto;
        color: var(--grey);
        font-size: 0.68rem;
        letter-spacing: 0.05em;
        line-height: 1.5;
        text-transform: uppercase;
    }

    .braille-bridge {
        width: 45px;
        height: 27px;
        flex: 0 0 auto;
        background-image: radial-gradient(circle, var(--ink) 2.4px, transparent 2.9px);
        background-size: 9px 9px;
    }

    @media (max-width: 820px) {
        .product-options {
            grid-template-columns: 1fr;
        }

        .product-option {
            min-height: 820px;
        }
    }

    @media (max-width: 540px) {
        .product-section {
            padding: 86px 0;
        }

        .product-option {
            min-height: 0;
            padding: 22px;
        }

        .option-meta {
            align-items: flex-start;
            flex-direction: column;
        }

        .option-copy {
            padding: 30px 0 26px;
        }

        .option-copy h3,
        .app-option .option-copy h3 {
            font-size: clamp(2.45rem, 12vw, 3.25rem);
        }

        .option-features li {
            padding-block: 14px;
        }

        .app-product-visual,
        .wearable-product-visual {
            min-height: 330px;
        }

        .app-product-visual {
            min-height: 640px;
            align-items: flex-start;
            justify-content: center;
            padding: 60px 0 28px;
        }

        .option-phone {
            width: min(80%, 250px);
        }

        .transport-lines {
            top: 15px;
            left: 50%;
            gap: 5px;
            font-size: 0.5rem;
            grid-template-columns: auto repeat(4, 6px) auto;
            transform: translateX(-50%);
        }

        .transport-lines i {
            width: 6px;
            height: 6px;
        }

        .wearable-product-visual img {
            width: min(96%, 420px);
        }

        .wearable-product-visual {
            min-height: 460px;
        }

        .signal-one {
            width: 230px;
            height: 230px;
        }

        .signal-two {
            width: 320px;
            height: 320px;
        }

        .hands-free-note {
            right: 0;
        }

        .option-action {
            margin: 0 -22px -22px;
            padding-inline: 22px;
        }

        .product-bridge {
            align-items: flex-start;
        }
    }

    @media (prefers-reduced-motion: reduce) {
        .option-action,
        .option-action > span:last-child {
            transition: none;
        }
    }
</style>
