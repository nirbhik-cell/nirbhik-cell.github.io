---
title: "A Fibre Fuse, Five Gutter Balls, and a Question I Can't Answer Yet"
date: 2026-12-01
author: Nirbhik Gupta
tags: [internship, IIT Bombay, fibre optics, four-wave mixing, supercontinuum, research diary]
---

# A Fibre Fuse, Five Gutter Balls, and a Question I Can't Answer Yet

One of our runs failed, and we got to watch a fibre fuse.

For a second nobody did anything. Then everyone moved at once to shut the setup down, because the beam in that fibre is not something you stand and admire. Then the room went quiet. Then everyone started talking over each other.

A fibre fuse is a bright spot of damage that travels along the glass. It is the kind of thing you read about in a paper and assume you will never see in person. I should have been disappointed about the experiment, and I was, for roughly ten seconds. After that I was just happy to be standing in that room. The light I had been modelling on a laptop for weeks had done something real inside a strand of glass thinner than a hair, and it had done it right in front of us.

That one bad run taught me more about high power fibre than a good day of data would have. It also made the whole subject feel physical in a way my simulations had not yet managed. Before that afternoon the fibre was a line in a code file. After it, the fibre was a thing that could break.

This post is about how I ended up in that room, what I am trying to work out while I am there, and the people who made it the best part of my third year. It is long. I wanted to get the physics down properly, because writing it out forces me to find the parts I do not understand yet, and there are plenty of those.

## Arriving nervous

I am a BS-MS Physics student at IISER Mohali, and this is my second research internship. The first, at IISER Mohali in the summer of 2025, taught me that research is mostly patient debugging with the occasional flash of insight. By the end of it I wanted a problem I could hold for months instead of weeks. In May 2026 I started a hybrid internship at IIT Bombay.

I walked into the lab on the first day nervous. I did not know the city and I did not know anyone in it. The project waiting for me was one I understood about half of, and everyone around me seemed to know the other half already.

Loneliness was the hardest part, and I would rather say that plainly than pretend the internship was one long highlight reel. The neighbours in my hostel were not the friendly ones I had hoped for, and the evenings were quiet for a while. What fixed it was the lab. My lab mates were so good to me that on the bad days they were the thing that got me through, and I will come back to every one of them below.

## What light does inside glass

Start with the ordinary picture. A laser sends light into a fibre, the light travels down the core, and it comes out the other end at the same wavelength with a bit less power. At low power that picture is nearly right.

At high power it falls apart. Glass is not a perfectly passive medium. Its refractive index shifts slightly with the intensity of the light passing through it, an effect called the Kerr effect. A very intense beam therefore changes the glass it is travelling through, and the changed glass changes the beam. The light starts to interact with itself.

Two more ingredients matter for me. The first is dispersion: different wavelengths travel through glass at slightly different speeds. The second is Raman scattering, where light gives a little energy to vibrations of the glass and shifts toward longer wavelengths. Put the Kerr effect, dispersion and Raman scattering together in a long fibre at high power and a narrow laser line gradually turns into a broad, smooth spectrum called a supercontinuum.

In my experiment all of this happens in the infrared. There is nothing to see. The whole thing exists for me as a curve on a screen, power on the vertical axis and wavelength on the horizontal one, and every question I ask is a question about the shape of that curve.

## Four-wave mixing, and the swing

The mechanism I care most about is four-wave mixing, or FWM. Two photons from the pump disappear and two new photons appear. Energy has to balance, so if one of the new photons carries more energy than the pump photons, the other carries less. In the simplest case, with one pump wavelength, that reads

$$
2\omega_p = \omega_s + \omega_i,
$$

where $\omega_p$ is the pump frequency, $\omega_s$ is the signal (the higher energy photon) and $\omega_i$ is the idler (the lower energy one). Physicists call this the degenerate case, because both disappearing photons come from the same pump. When the two disappearing photons come from different wavelengths the process is non-degenerate, and the bookkeeping becomes

$$
\omega_1 + \omega_2 = \omega_3 + \omega_4.
$$

Energy balance is necessary, but it is not enough. The waves also have to stay in step as they travel down the fibre, or the new photons cancel themselves out almost as fast as they are made. The cleanest way I have found to think about this is a child on a swing. If you push in rhythm, each push adds to the motion and the swing climbs. If your timing drifts, your pushes start to work against the swing, and it goes nowhere.

The pump and the new waves move through the fibre at slightly different speeds, so their timing drifts. The phase mismatch measures how fast. For the degenerate case I write it as

$$
\kappa = \Delta\beta + 2\gamma P,
$$

where $\Delta\beta$ is the mismatch that comes from the fibre's dispersion, $\gamma$ is its nonlinear coefficient and $P$ is the pump power. The second term is the Kerr effect pushing back. When $\kappa$ is small the new waves keep growing along the fibre. When $\kappa$ is large they die out. Almost everything I have done in the lab has been, in one way or another, a hunt for combinations of wavelengths where $\kappa$ is small enough to matter.

Now let it repeat. The waves created by one FWM event become pumps for the next one, and those new events create waves that become pumps in turn. That cascade is how four-wave mixing helps build a broad spectrum, and it is the thing I am trying to simulate properly.

## The setup, and the data

The experiment is simple to describe. A 130 W laser diode pumps a standard ITU-T G.652.D single mode fibre with a doped core. After 2050 m about 30 W is left. Some of that loss is the glass absorbing and scattering light, and some of it is power moved into new wavelengths. The output goes through a diffraction grating spectrometer, which spreads the light out by wavelength the way a prism does with visible light, and then into an optical spectrum analyser, the OSA, which records power against wavelength. We repeat the measurement at different pump currents.

I have OSA spectra from three separate experiments, and I keep them apart on purpose. They were taken at different times under different conditions, and merging them would produce a neat picture of something that never happened. When I analyse them, I treat each on its own.

If you turn the current up, power grows around 1200 nm and around 1600 nm. Those bands are obvious, and the usual story handles them well. The part that bothers me sits at the edges of the spectrum. Energy shifts around 1000 to 1100 nm at the short end and 1700 to 1800 nm at the long end, and I have not found a satisfying explanation for either in the papers I have read.

Much of the earlier simulation work treats Raman gain as the ideal driving force behind the whole process. That does well in the middle of the spectrum and goes quiet at the edges. I do not think those authors are wrong about the middle. I think the edges need an additional ingredient, and the rest of this post is about the ingredient I suspect.

The first time I saw one of these spectra on the OSA I did not feel awe. I felt curious about why the peaks were where they were, and why anything was happening at the edges at all. That curiosity has not left.

## Hunting for pairs

My first plan was to go through the OSA data and find the FWM pairs. A pair, in my usage, means a pump together with the signal and idler it could produce. The two rules for an allowed pair are the ones above: energy has to balance, and the phase mismatch has to be small.

Instead of staring at a spectrum and guessing, I used my MATLAB model to generate a list of candidate pairs and then went to the data with that list in my hand. For the first pass I switched the Kerr effect off. With it off, only dispersion sets the mismatch, and the allowed pairs trace out a parabola when you place the pump on one axis and the signal and idler on the other. Reading the pairs off that curve is far easier than solving for them blind.

Then I checked each pair in the OSA spectra for a change in power as the pump current went up, down to changes as small as 0.1 dB. I started with degenerate pairs only and saved the non-degenerate ones for later. The results went into CSV files. I also rebuilt the analysis code so that it reads spectra from an input folder, with files named like A1 and A1.5, so that newer data can be dropped in and analysed without touching the code.

That work taught me a great deal about my own data. It also stopped being enough. At that resolution the data can tell me power moved, but it cannot tell me why. Two different mechanisms can produce the same small change in a spectrum, and the OSA does not know which one it is looking at.

## Rebuilding the code

Somewhere in the middle of all this I realised that the code I had been writing was a problem. It had started as a pile of MATLAB programs written while I was learning, and the OSA analysis and the physics had grown into each other. I could no longer tell which part of an answer came from the data and which came from the model. So I rebuilt it from the beginning and called the result Universal FWM.

I wrote some rules for myself before I wrote any code. Dispersion and nonlinearity models live in separate files, so I can add a new method and choose which one a run uses. Every setting I might want to change sits in one main file, so nothing is buried in the middle of a function. The data analysis stays out of the simulator entirely. And I do not approximate in silence: I never truncate interactions or change the physics to make a run faster, and any optimization I do make is documented and validated before I trust it. The same code should run the same physics on a laptop and on an HPC cluster.

For a while I planned to build the same thing in Python as well, so that the concepts would work in both languages. In October I dropped that and went MATLAB only. One solid implementation is worth more than two half finished ones, and I would rather finish one thing.

The core of the simulator is a solver for the generalized nonlinear Schrödinger equation, the GNLSE. In its general form it looks like this:

$$
\frac{\partial A}{\partial z} = -\frac{\alpha}{2}A + \sum_{k\ge 2}\frac{i^{k+1}\beta_k}{k!}\frac{\partial^k A}{\partial T^k} + i\gamma\left(1+\frac{i}{\omega_0}\frac{\partial}{\partial T}\right)\left(A(z,T)\int_{-\infty}^{\infty}R(T')\,|A(z,T-T')|^2\,dT'\right).
$$

Reading it from left to right: $A$ is the envelope of the light as it moves down the fibre, $\alpha$ is the loss, the $\beta_k$ terms are dispersion, and the last term carries both the Kerr effect and Raman scattering through the response function $R$. It is one equation, but it hides most of the fibre's behaviour. Solving it well is where the interesting problems are.

I do not plan to trust a single solver. The GNLSE model is going to be checked against two or three independent models, so that no single method can fool me. If the edges show up in one model and not in another, that is information too.

## The hypothesis, and the pivot

My working idea is that the energy transfer at the edges of the spectrum comes from non-degenerate four-wave mixing. The mechanism I imagine creeps in at small power, even when the phase mismatch is small, around 0.1, and a picture built only on Raman gain does not capture it.

In early November I changed direction. I put the OSA data aside and decided to work strictly on the theory and the computation. The pair list now covers both degenerate and non-degenerate cases, and it feeds the simulator, which has to answer the question directly: if I build the model honestly, do the edge transfers appear on their own? If they do, the hypothesis has support. If they do not, that is also a result.

It felt like a retreat when I did it. I had spent weeks on the data. In hindsight it was focusing, and I think the work is better for it.

As for what the simulations have shown so far: nothing yet. The simulator is still being built and validated, so I cannot tell you whether non-degenerate mixing explains the edges. I would rather say that than hand you a result I could not defend in front of Kavin bhaiya.

## The people

*Bhaiya means elder brother and didi means elder sister, in case you are reading from outside India.*

Kavin bhaiya is a senior PhD student in the lab and the main reason this internship worked. He taught me the basics of how everything in the lab works, including how to handle lasers carefully, which until then I had only read about. He answered my basic questions without making me feel small. He told me straight when I was wrong. He found time for me while finishing a thesis of his own. He taught at the setup itself, not at a whiteboard, and he felt more like a big brother than a senior.

What I picked up from him is harder to name than any one technique. He showed me how a researcher thinks: how to doubt a result you like, how to take a vague problem and break it into steps, and when to stop struggling and ask. He also used to do "oui" as a burp, which the lab has still not let go of.

Beena didi is helpful and fun in equal measure, which is exactly why she makes such an easy target for teasing. Saloni didi was warm like an elder sister, and honestly a bit like a therapist to me, because I ranted everything to her. Rudra bhaiya was funny and easygoing, the kind of person who makes a long day shorter. Ambiga didi was the quiet one, and once in a while she would drop some of her crazy lore. Arun sir kept the room lively with dry, sarcastic one liners. A lab with that sort of humour in it is a lab where people feel safe saying they made a mistake.

I was there mostly to assist and learn, so I spent a lot of time watching the group do the real work on the spectrometer experiment: aligning, measuring, and fixing the many small things that kept going wrong. It showed me how experimental physics actually runs. It is a team sport, and the spectra that gave me my research question came out of effort that was not mine.

## Everything that was not work

We had lunch together, and we took chai breaks that ran longer than they should have. Some of my best conversations about physics happened over chai and not at the bench.

One afternoon a few of us were playing Roblox in the lab when Arun sir walked in. He pretended not to notice. It was one of the funniest things that happened all internship.

We went bowling. Somebody rolled a 206, and none of us can remember who, which did not stop us from using that score to tease Beena didi for the rest of the evening. I gutter balled five times in a row. Five. The teasing started immediately and has not stopped, and I am not asking it to. You can fail in spectacular fashion in front of people who like you, and everyone still has a good evening. The fibre fuse taught me the same thing in a more expensive way.

We also trekked at Naneghat to see the reverse waterfall, and it was one of the best treks I have done. The climb was the best part. At one point we almost gave up and kept going anyway. At another point the group split up, and I ended up in the forest about a kilometre in. I found my own way back to the track. I will remember that walk for a long time.

To Kavin bhaiya, Beena didi, Saloni didi, Rudra bhaiya, Ambiga didi and Arun sir: thank you for teaching me, teasing me and making a new city feel like home.

## What the days look like

The hybrid arrangement suits me better than I expected. On campus I get the things that only happen in person: a quick question to a mentor, an argument at a whiteboard, someone glancing at a spectrum and saying one sentence that changes how I read it. From my own desk I get long simulation runs and the quiet needed to rewrite code.

A research day looks nothing like what people imagine. Most of it goes to checking a unit, or finding out why two curves that should agree do not, or realising an assumption I made last week was quietly wrong. The part that feels like physics is short. The part that feels like bookkeeping is long. I have come to think that both of them are the job.

## Where it stands

The simulator is still running tests. The edges of those spectra are still unexplained. Either non-degenerate mixing produces them in my model or it does not, and in both cases I will know more than I do today. When I do know, I will write the follow-up here.
