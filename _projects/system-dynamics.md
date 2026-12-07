---
layout: project
order: 6
title: System dynamics dissection of a drill
course: MAE 3260
summary: Taking apart a corded Ryobi drill and modeling it as an open-loop system, from trigger input to chuck speed, including the slip clutch and pole analysis.
technologies: [System modeling, Transfer functions, MATLAB simulation, Teardown]
image: /assets/images/3260/drill-housing.jpg
imagealt: Ryobi drill before and after removing its housing
---

For our MAE 3260 final group project, our team took apart a corded Ryobi D45CK drill and analyzed the control system behind it. We picked the drill because we use one all the time in team projects and wanted to understand what actually sets its speed and torque.

[Read the full group report (PDF)]({{ "/assets/3260-drill-report.pdf" | relative_url }})

![Ryobi drill before and after removing its housing]({{ "/assets/images/3260/drill-housing.jpg" | relative_url }})

## Team and division of labor

| Team member | Role |
|---|---|
| **Skyler (me)** | Experimental testing and measured metrics, transfer functions, steady-state response |
| Olivia | Open-loop features: the adjustable slip clutch and the direction change |
| Jonathan | System model, governing equations, block diagram |

My part was to get real numbers off the drill and turn the model into transfer functions and a steady-state prediction. Olivia analyzed the clutch and the forward/reverse switch, and Jonathan built the model and block diagram that the rest of the analysis is based on. We all helped take the drill apart and put it back together.

## System overview

The drill is an open-loop system with three inputs: how far the trigger is pressed, the forward/reverse switch, and the clutch setting. The motor's speed is geared down by a planetary gearbox to increase torque, and the clutch caps how much of that torque reaches the chuck. The resistance of whatever you're drilling acts as a disturbance torque.

![Open-loop block diagram: trigger displacement and direction feed the motor and gearbox, torque passes through the clutch with a disturbance torque, and the output is chuck speed]({{ "/assets/images/3260/block-diagram.jpg" | relative_url }})

## Testing and metrics (my work)

To measure output speed, I marked a screwdriver bit clamped in the chuck, held the trigger fully down, and filmed it in slow motion to time a full revolution. That gave a chuck speed of about **125 rpm**. We measured the gear reduction at roughly **28.4 : 1**, which puts the motor at about **3,550 rpm**. The drill runs on a standard 120 V outlet. We fully disassembled the drill to find the universal motor and the planetary gear stages, then reassembled it so it still works.

![Universal motor armature and stator (top) and planetary gearbox stages (bottom)]({{ "/assets/images/3260/motor-gearbox.jpg" | relative_url }}){: .inline-medium}

## Model

Motor torque scales with trigger displacement *x* (0 to 1), direction *S* = ±1, gear ratio *N*, gearbox efficiency *η* and motor gain *K*<sub>m</sub>:

<p class="eq"><i>τ</i><sub>m</sub>(<i>t</i>) = <i>η N K</i><sub>m</sub> <i>S x</i>(<i>t</i>)</p>

The clutch passes that torque until it hits its limit *τ*<sub>max</sub>, and the chuck follows a rotational balance with inertia *J*, damping *b* and disturbance torque *τ*<sub>d</sub>:

<p class="eq"><i>J ω̇</i> = <i>τ</i><sub>c</sub> − <i>τ</i><sub>d</sub> − <i>bω</i></p>

## Transfer functions (my work)

With a fixed direction and the clutch not slipping, the model is linear. Taking the Laplace transform gives the trigger-to-speed and disturbance-to-speed transfer functions:

<p class="eq">Ω(<i>s</i>) / <i>X</i>(<i>s</i>) = <i>η N K</i><sub>m</sub> <i>S</i> / (<i>Js</i> + <i>b</i>)</p>

<p class="eq">Ω(<i>s</i>) / <i>T</i><sub>d</sub>(<i>s</i>) = −1 / (<i>Js</i> + <i>b</i>)</p>

Both have a single pole at *s* = −*b*/*J*, so the time constant is *J*/*b*. The negative disturbance gain means a heavier load slows the drill, and since there is no speed feedback, nothing corrects for it.

## Steady-state response (my work)

At steady state the acceleration is zero, so driving torque balances load and damping:

<p class="eq"><i>ω</i><sub>ss</sub> = (<i>η N K</i><sub>m</sub> <i>S x</i> − <i>τ</i><sub>d</sub>) / <i>b</i></p>

Pressing the trigger harder raises speed, and a larger load lowers it. Once the clutch starts slipping, this equation no longer applies, because the clutch setting limits the torque.

## Clutch and direction change (Olivia)

The drill uses a universal motor, so flipping supply polarity doesn't reverse it. That's why the drill has a dedicated reversing switch, and why you should only reverse it when it's stopped: flipping at full speed causes a large current spike. The adjustable clutch is a spring-loaded ratchet that clicks past a set torque. It acts as a saturation limit, not a feedback loop. In simulation, clutch settings 12 and 24 (about 3 and 6 N·m) slip at about 0.87 s and 1.12 s while seating a screw. In drill mode the torque keeps climbing.

![Simulated screw torque and chuck speed at clutch settings 12 and 24 and in drill mode]({{ "/assets/images/3260/clutch-sim.jpg" | relative_url }})

## Poles and stability

Adding the motor's winding current makes the model second order. Linearized at full trigger, both poles are in the left half-plane, so it's stable. The slow pole dominates. Its time constant drops from about 1.11 s at no load to 74 ms under rated load, so settling time falls from about 4.4 s to 0.30 s.

![Poles of the linearized drill model at no load and rated load]({{ "/assets/images/3260/poles.jpg" | relative_url }})

## Course concepts used

Open-loop control, block diagrams, governing ODEs, disturbance inputs, saturation nonlinearities, transient and steady-state response, poles and stability, and damping.
