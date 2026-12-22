# Dynamic Rate Control for Retro Game Emulators

Dynamic Rate Control allows emulator frontends to synchronize both audio and video output at the same time, even when the emulating system has a different refresh rate and audio sampling rate than the gaming system that is being emulated.

The method works by dynamically adjusting audio resampling ratios in such ways that ideally, the audio buffer is never underrun nor overrun, thus avoiding blocking on audio. This in turn allows vertical synchronization for video. The audio pitch is adjusted when adjusting audio resampling ratios, but in practice so little, that it is inaudible to the human ear.

!!! Tip "Read this documentation in PDF form"
    This page is a conversion of the article by Hans-Kristian Arntzen (December 12, 2012). [The original PDF version](https://github.com/libretro/docs/blob/master/archive/ratecontrol.pdf) and [its LaTeX source](https://github.com/libretro/docs/blob/master/archive/ratecontrol.tex) are kept in the documentation repository.

Retro games are highly synchronous. Their audio output rates are linked directly to video refresh rates. Every video frame, the audio chip generates on average a fixed amount of audio samples. Before continuing to emulate the next frame, the generated audio samples must be pushed to an audio buffer of fixed size.

If there is not enough space in the audio buffer, the emulator must wait (block) for the buffer to become ready for writing. This is a non-ideal situation as while the emulator is blocking on audio, a vertical refresh might be missed entirely, thus creating stuttering video.

## Ideal synchronization

For an emulator of a retro game system, a key factor in smooth video is vertical refresh synchronization (**VSync**), where each frame of the game maps to a single frame on the monitor. Audio must also be pushed to the speakers without any audio dropouts. This double synchronization requirement poses a problem as any form of synchronization to one modality will negatively affect the other.

This is a real problem as an emulator has no way of guaranteeing perfectly equal video refresh rates and audio sampling rates as the original system.

On conventional computer hardware, there is no perfect way of knowing the real monitor refresh rates and audio sampling rates either due to tolerances on oscillators.


## Scope of method

As this method aims to implement a method for synchronization when VSync is used, this method is only useful when game frame rate is close to monitor frame rate. If this is not the case, other methods should be employed.


## Method

This method assumes that audio from the emulator is output at regular intervals, e.g. every video frame. The method also assumes that audio is resampled from the game system sampling rate to the sound cards sampling rate. The resampling ratio will be dynamically adjusted every time audio is resampled and subsequently pushed to the audio buffer.

### Definitions

| Symbol | Meaning                                                   |
|:------:|-----------------------------------------------------------|
| <span data-tex="f_v"><i>f<sub>v</sub></i></span>  | Emulated game system frame rate (FPS)                     |
| <span data-tex="f_a"><i>f<sub>a</sub></i></span>  | Emulated game system sampling rate (Hz)                   |
| <span data-tex="r"><i>r</i></span>    | Emulated game system samples per frame <span data-tex="f_a / f_v"><i>f<sub>a</sub></i>&nbsp;/&nbsp;<i>f<sub>v</sub></i></span>        |
| <span data-tex="m_a"><i>m<sub>a</sub></i></span>  | Emulator system sampling rate                             |
| <span data-tex="m_v"><i>m<sub>v</sub></i></span>  | Emulator system monitor refresh rate                      |
| <span data-tex="m_a'"><i>m′<sub>a</sub></i></span> | Estimated emulator system sampling rate                   |
| <span data-tex="m_v'"><i>m′<sub>v</sub></i></span> | Estimated emulator system monitor refresh rate            |
| <span data-tex="R"><i>R</i></span>    | Emulator system samples per frame <span data-tex="m_a / m_v"><i>m<sub>a</sub></i>&nbsp;/&nbsp;<i>m<sub>v</sub></i></span>             |
| <span data-tex="R'"><i>R′</i></span>   | Estimated emulator system samples per frame <span data-tex="m_a' / m_v'"><i>m′<sub>a</sub></i>&nbsp;/&nbsp;<i>m′<sub>v</sub></i></span> |
| <span data-tex="A_b"><i>A<sub>b</sub></i></span>  | Current amount of samples in the audio buffer             |
| <span data-tex="A_B"><i>A<sub>B</sub></i></span>  | Capacity (in samples) of the audio buffer                 |
| <span data-tex="d"><i>d</i></span>    | Allowed deviation in audio pitch                          |

### Resampling audio

Every time the game system outputs audio, it is resampled with some ratio. It is here assumed that the game system outputs a video frame worth of audio at a time. While the formulae are invariant to how often audio is written to audio buffers, this assumption is made for simplicity.

The correct resampling ratio is estimated to be <span data-tex="R' / r"><i>R′</i>&nbsp;/&nbsp;<i>r</i></span>, thus pushing <span data-tex="R'"><i>R′</i></span> samples of audio per frame on average. In the duration of a frame, on average, <span data-tex="R"><i>R</i></span> audio frames will have been played to the speakers and thus removed from the buffer.

<p align="center" data-tex="\Delta A_b = R' - R \tag{1}">Δ<i>A<sub>b</sub></i> = <i>R′</i> − <i>R</i> &emsp;&emsp; (1)</p>

We see that unless <span data-tex="\Delta A_b = 0">Δ<i>A<sub>b</sub></i>&nbsp;=&nbsp;0</span>, it is inevitable that the audio will either underrun (<span data-tex="A_b \leq 0"><i>A<sub>b</sub></i>&nbsp;≤&nbsp;0</span>), or block due to buffer being full (<span data-tex="A_b \geq A_B"><i>A<sub>b</sub></i>&nbsp;≥&nbsp;<i>A<sub>B</sub></i></span>). Both these situations are not acceptable as underruns would cause audible audio dropouts, and blocking would block the emulator from emulating more frames, and thus greatly increasing the chance of missing a VBlank, which is not acceptable as well. Blocking however, is far more preferable than underrunning.

As with any estimator, it is impossible to guarantee that <span data-tex="R'"><i>R′</i></span> can be perfectly estimated. Therefore, it is impossible to guarantee that underrun nor blocking occurs.

### Dynamic rate control

The proposed method will dynamically adjust the resampling ratio <span data-tex="R' / r"><i>R′</i>&nbsp;/&nbsp;<i>r</i></span>. Changing this ratio will adjust audio pitch as well. To ensure that these adjustments are not audible to the human ear, the range of adjustment will be limited by <span data-tex="d"><i>d</i></span>.

Using <span data-tex="d"><i>d</i></span>, the maximum pushed samples will be <span data-tex="R' \left(1 + d\right)"><i>R′</i>(1&nbsp;+&nbsp;<i>d</i>)</span>, and similarly, minimum will be <span data-tex="R' \left(1 - d\right)"><i>R′</i>(1&nbsp;−&nbsp;<i>d</i>)</span>. <span data-tex="d"><i>d</i></span> must be chosen so that <span data-tex="R"><i>R</i></span> falls between minimum or maximum. This depends on the confidence of the estimate <span data-tex="R'"><i>R′</i></span>.

The revised update formula will look like this:

<p align="center" data-tex="\Delta A_b = \left[ 1 + \left( \frac{A_B - 2A_b}{A_B} \right) d \right] R' - R \tag{2}">Δ<i>A<sub>b</sub></i> = [1 + ((<i>A<sub>B</sub></i> − 2<i>A<sub>b</sub></i>) / <i>A<sub>B</sub></i>) <i>d</i>] <i>R′</i> − <i>R</i> &emsp;&emsp; (2)</p>

The formula will decrease resampling ratio if audio buffer is over half full, and similarly increase resampling ratio if buffer is below half full.

### Stability

To ensure that the method is stable, i.e. that <span data-tex="A_b"><i>A<sub>b</sub></i></span> will converge to a certain value, we assume a continuous model for pushing audio.

<p align="center" data-tex="\frac{\delta A_b}{\delta f} = \left[ 1 + \left( \frac{A_B - 2A_b}{A_B} \right) d \right] R' - R \tag{3}">δ<i>A<sub>b</sub></i> / δ<i>f</i> = [1 + ((<i>A<sub>B</sub></i> − 2<i>A<sub>b</sub></i>) / <i>A<sub>B</sub></i>) <i>d</i>] <i>R′</i> − <i>R</i> &emsp;&emsp; (3)</p>

<p align="center" data-tex="\frac{\delta A_b}{\delta f} + \frac{2dR'}{A_B} A_b = R' \left(1 + d\right) - R \tag{4}">δ<i>A<sub>b</sub></i> / δ<i>f</i> + (2<i>dR′</i> / <i>A<sub>B</sub></i>) <i>A<sub>b</sub></i> = <i>R′</i>(1 + <i>d</i>) − <i>R</i> &emsp;&emsp; (4)</p>

The differential equation in (4) can be solved as

<p align="center" data-tex="A_b = A_B \frac{R' \left(1 + d\right) - R}{2dR'} + C_0 \exp \left( -\frac{2dR'}{A_B} f \right) \tag{5}"><i>A<sub>b</sub></i> = <i>A<sub>B</sub></i> · (<i>R′</i>(1 + <i>d</i>) − <i>R</i>) / (2<i>dR′</i>) + <i>C</i><sub>0</sub> exp(−(2<i>dR′</i> / <i>A<sub>B</sub></i>) <i>f</i>) &emsp;&emsp; (5)</p>

Given time (<span data-tex="f \rightarrow \infty"><i>f</i>&nbsp;→&nbsp;∞</span>), this expression converges to

<p align="center" data-tex="A_{b,c} = A_B \frac{R' \left(1 + d\right) - R}{2dR'} \tag{6}"><i>A<sub>b,c</sub></i> = <i>A<sub>B</sub></i> · (<i>R′</i>(1 + <i>d</i>) − <i>R</i>) / (2<i>dR′</i>) &emsp;&emsp; (6)</p>

If <span data-tex="R'"><i>R′</i></span> is the ideal estimate, <span data-tex="R' = R"><i>R′</i>&nbsp;=&nbsp;<i>R</i></span>, the expression converges to

<p align="center" data-tex="A_{b,c} = A_B / 2 \tag{7}"><i>A<sub>b,c</sub></i> = <i>A<sub>B</sub></i> / 2 &emsp;&emsp; (7)</p>

which is the best case, as having a half full buffer means most possible wiggle room for jitter.

### Updating ratio estimate R'

After time, it is assumed that <span data-tex="A_b"><i>A<sub>b</sub></i></span> will converge to <span data-tex="A_{b,c}"><i>A<sub>b,c</sub></i></span>. Due to jitter, and various non-ideal behavior, only an estimate of <span data-tex="A_{b,c}"><i>A<sub>b,c</sub></i></span>, <span data-tex="\hat{A}_{b,c} = \bar{A}_b"><i>Â<sub>b,c</sub></i>&nbsp;=&nbsp;<i>Ā<sub>b</sub></i></span> can be obtained.

<p align="center" data-tex="\frac{\hat{R}'}{R} = \frac{A_B}{\left(1 + d\right) A_B - 2d\hat{A}_{b,c}} \tag{8}"><i>R̂′</i> / <i>R</i> = <i>A<sub>B</sub></i> / ((1 + <i>d</i>) <i>A<sub>B</sub></i> − 2<i>d</i><i>Â<sub>b,c</sub></i>) &emsp;&emsp; (8)</p>

The ratio estimate <span data-tex="R'"><i>R′</i></span> can thus be re-estimated accordingly. This method of re-estimating the ratio might however not be the best. Directly estimating <span data-tex="m_a'"><i>m′<sub>a</sub></i></span> and <span data-tex="m_v'"><i>m′<sub>v</sub></i></span> should yield more confident results, but this is outside the scope of this article.


## Results

A synthetic test was carried out to test how the method would react to a common scenario for this method. An emulation of Super Nintendo Entertainment System (SNES) was matched to an emulating system. To test effects of jitter, the frame time was assumed to follow a normal distribution. Thus, <span data-tex="R"><i>R</i></span> in (2) followed a normal distribution.

**Table 1:** Timings

| System           | FPS (Hz) | Sample rate (Hz) |
|------------------|----------|------------------|
| SNES             | 60.0988  | 32040.5          |
| Emulating system | 59.88    | 48000.15         |
| Estimated system | 59.95    | 48000.0          |

**Table 2:** Test parameters

| Parameter            | Value |
|----------------------|-------|
| <span data-tex="d"><i>d</i></span>                  | 0.005 |
| Frame time deviation | 2%    |

![Audio buffer size and relative pitch for every simulated frame](../../image/development/dynamic-rate-control-results.png)

**Figure 1:** Results with 2% standard deviation on frame time

The results are shown for audio buffer size over time and the pitch modulation for every simulated frame. Audio pitch modulation deviation was estimated to 0.062%, significantly lower than the <span data-tex="d"><i>d</i></span> value, which allowed for a maximum deviation of 0.5%.

The audio buffer is never filled nor underrun, which would allow every single VBlank to be met, while maintaining audio sync.


## Discussion

### Effect of d

Ideally, <span data-tex="d"><i>d</i></span> should be as low as possible to avoid large deviations in pitch, but at the same time, a too low value for <span data-tex="d"><i>d</i></span> will not be able to compensate for the difference between <span data-tex="R'"><i>R′</i></span> and <span data-tex="R"><i>R</i></span>. From testing in the emulator frontend RetroArch, a factor of <span data-tex="d \geq 0.002, d \leq 0.005"><i>d</i>&nbsp;≥&nbsp;0.002,&nbsp;<i>d</i>&nbsp;≤&nbsp;0.005</span> has been found to give satisfactory results.

This method does not propose a method of determining the best <span data-tex="d"><i>d</i></span> factor.

### Audibility

As audio pitch is altered, there is a question of audibility. Given a small enough <span data-tex="d"><i>d</i></span>, it's clear that the effect would be completely inaudible as all oscillators in a DAC have tolerances and jitter to some degree. It is also reasonable to believe that some persons are able to notice a smaller <span data-tex="d"><i>d</i></span> than others.

Some testing must be carried out to find a <span data-tex="d"><i>d</i></span> that is inaudible in subjective tests.


## Conclusion

This method shows that it is possible to obtain synchronization to both VBlank and audio without having a perfect estimate of the emulating systems frequencies. As long as the estimates are reasonable close to the real values, the dynamic rate control method proposed here is able to smooth out the differences.

<div>
<link rel="stylesheet" href="https://unpkg.com/katex@0.19.1/dist/katex.min.css" integrity="sha384-WwGtaC6ywCHxA5cstpj/3+xIZvTez8dq2IcBQaXRkenHZ7FVVq1ZROtURwfbtTlG" crossorigin="anonymous">
<script src="https://unpkg.com/katex@0.19.1/dist/katex.min.js" integrity="sha384-a1WQdjRj162i159OYq041X6I4K8NenkrI09LlPmiHg0YOb7CR+wJOraXwK9abpnE" crossorigin="anonymous"></script>
<script>
if (window.katex) {
  document.querySelectorAll("[data-tex]").forEach(function (element) {
    try {
      katex.render(element.dataset.tex, element, { displayMode: element.tagName === "P" });
    } catch (error) {
      console.warn("Formula left as plain text:", element.dataset.tex, error);
    }
  });
}
</script>
</div>
