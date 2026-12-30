+++
date = '2026-10-04T17:37:23-07:00'
title = '2026 Q4 Timecards'
+++

---

## Sunday 2026/12/27

* 10.5 hours today, 879 hours this track year.

Sunday run day then help turn around club owned equipment.

#### 8:30AM - 7:00PM (10.5 hours)

A cold morning made it hard to get out of bed but once I got to the club it
was full speed ahead!

First on the checklist was whether ESM2+ESM3 was working
and the answer was no. I opened up panel E and was surprised to see none of the
state LEDs were lit. Pushing test button illuminated the button detect LED but
didn't change state. Tapping and pushing the board (bad solder joint test) had
no effect. Probing voltage confirmed motor power polarity had not changed. I
turned panel E off and back on and that allowed the board to power up in main
state. After that it worked as expected. Looks like the board powered up in an
undefined state. We need a way to ensure it powers up in a good state. Either
that or rig up a power switch just for this board so we can keep power cycling
it until it works.

Second task was LSM2, main/Bagley trailing switch. Not only was it tight for
trains exiting siding in the current direction, there's bad news for the
upcoming direction: when switched to Bagley there's too big of a gap that will
cause derailments rather than switching correctly.

![LSM2 gap](./20261226_lsm2_gap.jpg)

Fiddling with some double locked nuts on the switch arm allowed me to narrow
the gap but not close it. It's good enough for Chessie but I'm not sure if it's
good enough for everyone. I'd want Harper or someone to double check my work
before declaring this fixed.

![LSM2 gap narrowed](./20261227_lsm2_adjustment.jpg)

Then while I was out there, probed voltages associated with LB9 which is
showing a detector fault. ~15V at power board output, ~11V at detector board
terminals, and ~2.9V at rail feed wire. Conclusion: underground wiring between
panel L and block LB9 had degraded.

Then it was time to put the tools away and start helping with Sunday public run
operations. Once the initial startup was running, I went over and pulled out
Sankey so our guests have at least one steam locomotive to look at. Then it was
miscellaneous errands, including running SF163 so Blake can go to lunch.

After public run concluded it was reversal time! SF163 reversed alongside its
always-attached bench car set. Lincoln on SPSF and Cook on UP1989 reversed
while pulling bench sets 3 and 4. Famolare reversed SPPA and Center cab work
engine along with the track sucker. I took Chessie through while pulling bench
car set #5, then took CN2002 pulling both #1 and #2 bench car sets. That
leaves set #6 yet to be reversed but I'm out of locomotives I can run that need
reversing. Well, I do have my little pathfinder, but it doesn't have the grunt.

![Rail equipment staged for reversing](./20261227_staging_for_reversal.jpg)

---

## Saturday 2026/12/26

* 8.5 hours today, 868.5 hours this track year.

Solo signals work day

#### 8:00AM - 2:00PM (6 hours)

Morning signal tour found the Nelson tunnel switches unresponsive. This has
happened before but the board would wake up later. I opened up panel E to see
if I can get more data. I can see a LED illuminate in sync with pressing the
test button, but none of the other LEDs change. I probed voltage to verify none
of the motor power terminals reversed their polarity, either. After this
probing the board woke up, no idea why.

After the board woke up I pushed buttons and watched status LEDs to understand
what they mean:
* Three on the left side are status LEDs. Top left green means track 1, center
left white means main line, bottom left green means track 2.
* Red in the center is safety lockout. Button presses are ignored when locked
out.
* Right of center is a blue power LED.
* Top right is a green LED that illuminates when button is pressed, unless
lockout is active in which case it will stay dark regardless of button state.

![ESM2+ESM3 switch motor board status LEDs labeled](./20261226_esm2_3_status_leds.jpg)

Once the motor board woke up and started working, I went back to our old
nemesis ESM3. Last Sunday morning it refused to throw towards main in the
morning but then it started working and kept working for the rest of the day.
I opened the enclosure looking for a loose connection and the best candidate is
one of the connectors on the main side limit switch. It was on and it wasn't
wiggling loose but it took hardly any effort to pull it off the terminal blade.
I tightened the connector a bit and used a dab of conductive grease when I put
it back in. Let's see if that does the trick.

Another issue last Sunday was ASM1 at Disney crossing causing a derailment. I
inspected the switch after the locomotive was back on the track and didn't see
anything wrong then. I looked again and didn't see anything wrong either. But
I brushed some pine needles clear and squirted some lubricant. Maybe that will
help.

Last on the Sunday problem list is the Bagley trailing switch (LSM2) and darn
that spring holds really tight on mainline! I can see how it would derail light
weight cars exiting Bagley. Not too sure what I should do about this, I'll ask
around.

#### 3:30PM - 6:00PM (2.5 hours)

Started installing bond wires on the newly installed switch for the siding. The
switch isn't switching yet, but we need to ensure electrical signal integrity
for the mainline traversing through that section of track.

After bond wires were installed I headed out to the west end and saw a false
red for Bagley siding. LB9 feed wire terminals read 11V, far too high. It's
dark now so I'll look into this more later.

---

## Sunday 2026/12/20

* 8.5 hours today, 860 hours this track year.

Disney Sunday operations crew.

#### 7:30AM - 4:00PM (8.5 hours)

Started the day with signals check, where we found a false red approaching
the diamond (signal IH) traced to a loose bond wire. Not broken, and it's
one of the newer wires, but one of the screws wasn't tightened all the way
so one end of the wire is dangling. No idea how that happened but tightening
the screw seemed to have fixed it.

The next problem was only a few feet away: ESM3 could not switch from track 2
back to mainline, and resulted in misleading signal EJ to boot. The behavior
made me think it's a motor limit switch issue. I opened the cover and found
nothing amiss, and at that point ESM3 worked again. No idea what changed, very
frustrating.

A few trains used Bagley siding out on the west end and while the entry switch
LSM1 worked well the exit switch LSM2 did not. After several derailments
(including a caboose I was on) trains stopped using the siding.

ASM1 also caused a derailment after public runs concluded. The report was that
the switch didn't throw all the way. Unfortunately, the visibility is not great
due to the curvature so by the time we see the problem it's too late to stop.
And again, I took it apart and found nothing amiss.

I ran CN2002 through lunch break while Alexander went to eat, and SF163 for
the final hour after McCabe had to leave. Beyond that it was a lot of running
around checking things out.

---

## Saturday 2026/12/19

* 2.5 hours today, 851.5 hours this track year.

A bit of signals work after play.

#### 4:00PM - 6:30PM (2.5 hours)

Main focus of the day was putting together my locomotive, repaired with new
capacitors in the motor controllers. While taking it on a few test laps I
also kept an eye open for signals issues.

First thing was to revisit KA micro switch as the reversing track might be
important soon. I opened the enclosure and cleaned it out, then the signal
indicated correctly. I put the lid back on, and the problem was back. There
are a few pieces of bent metal in the switch machinery and I think the
enclosure is physically interfering with the micro switch.

![KA switch with bent pieces](./20261219_ka_switch_bent_metal.jpg)

After that I went to check out a false red I saw at Disney crossing signal AA
which came and went throughout the day. When I noticed it also caused a false
red in AB and AC the answer was clear: something is wrong with block AB3. I
found two busted bond wires and replaced them both, which should solve it.

The disturbing part is the intermittent false red. The bond wires were fully
severed and there's no conductivity in the associated rail joint. When the
fault LED went dark I measured the voltage: still ~16V! It's not that the rail
connection is intermittent, it is the detector board fault detection that is
intermittent. This is bad juju and something to be aware of as a possibility
for future diagnosis.

---

## Thursday 2026/12/17

* 6 hours today, 849 hours this track year.

Another half day of signals.

#### 1:00PM - 7:00PM (6 hours)

We spent the morning starting with rearranging rail equipment on Strawn tracks
to make room for Streit trolley in Richardson 5. That was quite the shuffle.
Then we checked Chessie against an LFP 36V battery candidate for upgrading its
storage capacity. None of that counted as club work so time card didn't start
until after lunch when Strawn and I spent the afternoon on signals. We checked
both directions and HA/HB priority was the top of my list, but it worked fine
today. Same as LH/LI who behaved properly. JSM1 failed the first few presses
but after we opened up panel J and set up instrumentation ready to diagnose...
it started working properly.

Intermittent issues, ugh!

What did misbehave today was KA which failed to show red/blinking red when the
switch is set to the reversing track. RF isn't showing status of its
corresponding switch correctly, either. Both are likely rail switch position
sensing microswitch issues.

But other than that things are looking good for operations in both directions!

After Strawn left I started poking around inside the signals equipment storage
room IS2, orienting myself to the resources available within. This is going to
be a big project across multiple days due to the amount of materials stuffed in
that room. And that isn't even the "main" room IS1.

---

## Tuesday 2026/12/15

* 5.5 hours today, 843 hours this track year.

Half day of signals.

#### 8:00AM - 1:30PM (5.5 hours)

Struggled mightily to figure out what the heck is going on with GSM1. The
erratic behavior makes debugging a hair-pulling exercise in frustration.
Strawn gave me a few boards with question marks, and I found the switch
motor board in that set doesn't work at all. The motor output terminals are
never energized. Something for the electrical work bench later.

The best result of the day came from swapping GSM1 and GSM2 switch motor
control boards. After I did that, GSM1 worked reliably and GSM2 was erratic.
Even more proof it is the switch motor board, but still no closer to
understanding why. Still, it gives us a reliable motor for the current
direction, I guess I need to return and swap them again after January 1st.

I then went out to the new siding to see why we don't have a detector fault
even though the siding crew cut off all bond wires. Looks like the fresh
rail joiners are making good enough electrical contact to stay within the
detection window, but that won't last as things start to rust. We'll have to
install bond wires at some point.

![Severed bond wire at fresh rail joint](./20261215_severed_bond_wire_at_fresh_rail_joint.jpg)

Switched to squirrel war and moved a gondola of dirt from Crystal Springs
over to west end of O'Brien-Moore Bridge. I found only one new hole today and
it ran under a decayed rail tie so I had to search for rocks that can fit in
the gap to drop them in the hole before covering it with dirt. Let's see if
that works out.

During final verification lap I saw LH/LI showing red when there was no
block detection ahead and there was no red coming the other way. This board
is known to be problematic and we may end up having to replace it. Putting the
gondola back in the pit I also saw HA/HB failing to show priority and that's a
detect block fault we'll have to diagnose later.

---

## Monday 2026/12/14

* 9 hours today, 837.5 hours this track year.

Engine No. 8 boiler removal

#### 8:00AM - 12:00PM (4 hours)

Recruited to be part of the boiler removal crew with a target start time of
9AM. I arrived at 8AM to beat the traffic and thought I would be helpful by
bringing No. 8 out of the barn. I managed to derail the trailing truck right
after it rolled off the transfer table. Due to the curvature of the track in
that area, I had to fight the torque exerted by the drive wheels. That was a
bear to re-rail! But it could have been worse: I could have dropped it off the
transfer table. Glad that didn't happen.

Things got rolling shortly after 9AM and fastener after fastener came out. It
was very instructive to see one thing after another come free. I have no desire
to own a machine like No. 8 but I hope to pick up generalities that are
applicable to other engines in my future.

We got the cab and most user controls off by the time we were slowing down from
low blood sugar. By the time we were stymied by a stubborn pipe in the sight
glass assembly, it was time for a lunch break. We'll spray some PB Blaster and
let it soak while we eat.

#### 12:30PM - 5:30PM (5 hours)

After lunch the sight glass was removed and we proceeded onward with removing
boiler attachments. Then the boiler jacket was removed, the old contaminated
insulation blanket tossed. Diesel burner area was very dirty and sooty and I
got my face very dirty while struggling with heat-cycled bolts in that area.
Another annoying heat-cycled area is the smokebox, where we came away with two
broken faceplate bolts. Trying to loosen stuff inside the smokebox proved to
be extremely difficult due to the tight space. We could barely fit a wrench in
there, never mind space to turn it or to get good leverage. We ultimately
resorted to cutting a plumbing piece in half with a reciprocating saw. The
hope is that, once the boiler was separated from the smoke box, we could better
access these plumbing pieces for a more graceful removal and replace the cut
off piece with a new equivalent.

![Engine No. 8 Boiler Removed](./20261214_no_8_boiler_removed.jpg)

---

## Sunday 2026/12/13

* 8 hours today, 828.5 hours this track year.

Public run day

#### 8:00AM - 4:00PM (8 hours)

A cold and largely uneventful Sunday run day. Strawn and I started the morning
with signals verification, including a lap where my new pathfinder locomotive
lead Chessie around the lap so we can see which yellow signals weren't working
right. All of the failures were due to problems communicating between panels.

We then pulled out SF163 as nobody else had done so. After staging it in the
station we were both called to other tasks. UP1989 and SF657 handled the light
early crowd and later McCabe was called in to run SF163 once traffic picked up.

I took over for McCabe mid-afternoon and finished the afternoon, putting it
away in the barn. I then brought my pathfinder back out to lock the west gate
and verified signals were still good on the public route.

---

## Saturday 2026/12/12

* 8.5 hours today, 820.5 hours this track year.

Signals work during monthly club work day.

#### 8:00AM - 12:00PM (4 hours)

Started the morning with a signals survey to build my task list for the day.
I saw a false red on HG (Davis entrance) but deferred working there to stay
out of the way of the stump removal crew. I decided to work on BA instead as
it is stuck on red/yellow regardless of state of BSM1. The first suspect was
the position sensing micro switch, but after I cleaned out the enclosure I
could measure its electrical behavior and confirmed it was correct. Attention
then moved to panel B and the XO board, which never switches away from siding
state. I thought the relay was stuck until I disconnected the signal wire and
the relay clicked over just fine. There was a multi kilo ohm resistance when it
should be open circuit, allowing enough current to pass to keep the relay coil
energized. I was ready to blame underground wiring when I remembered there was
a circuit board under the motor inside the enclosure. The screws holding the
enclosure had all corroded, which was consistent with the corrosion on the
circuit board. Ohm meter probing quickly confirmed that was where the unwanted
electrical path was.

![BSM1 motor contamination](./20261212_bsm1_contamination.jpg)

Signal BA started indicating correctly after I bypassed the decaying circuit
board using wire nuts filled with conductive grease. This is a win, but the
decay means it's only a matter of time before the motor control portion of
this board fails as well.

Looping around main I saw the siding crew had put their work train off on the
steaming bay to keep it out of main line, this is good. But they forgot to
flip the switch back to main afterwards, which is not ideal. But signal XA
didn't indicate it was still diverging to the bays, and that's bad! After
cleaning the sensor enclosure and lubricating all moving parts, signal XA
indicates correctly again.

#### 2:00PM - 6:30PM (4.5 hours)

After lunch I went to look at ISM2, which handles main/valley for the Jan-June
direction. It did not throw all the way and I got even more worried when I
realized it was not because of premature motor limit switch stop. It was worse
than that, the motor was stalled! This made all panel I signal lights visibly
dimmer from dropped voltage level. And if left as is, would burn out either
the motor or the motor control board. None of which is a desirable outcome.
Opening up motor enclosure found a horrific ant infestation plus multiple
spiders camped at that buffet line and a similar story was repeated in the
position sensor enclosure. The spider webs were so tough it felt and sounded
like ripping fabric as I cleaned it out. No wonder things struggled to move.

![ISM2 sensor webbed](./20261212_ism2_position_sensing_switch.jpg)

After they were cleaned and lubricated, there was a remaining mechanical
problem that caused the entire gearmotor mechanism to twist as the arm turned.
But the arm does turn all the way now, in both directions, so I'll leave the
mechanical issue for another day.

Seeing that the stump removal crew had called it a day, I went back into Davis
mine to investigate the HG false red I saw in the morning, except it is now
a false green that doesn't turn red as Chessie entered. This is like GG a few
days ago and the cause was the same: a broken bond wire corresponding to a rail
joint that hasn't gone full open circuit. Replacing the bond wire fixed it.

After that I decided I had enough of signals for one day and proceeded to shovel
some dirt from along Crystal Springs to the west end of O'Brien-Moore Bridge.
There were three impressively large squirrel tunnels that needed to be filled
with rocks and dirt.

And finally, in preparation for work scheduled for Monday, I rolled out club
engine No. 8 and liberally sprayed PB Blaster on all the threaded connections I
can see leading to the boiler.

---

## Monday 2026/12/7

* 4 hours today, 812 hours this track year.

Signals check and SF163 maintenance before board meeting

#### 2:45PM - 6:45PM (4 hours)

Started the afternoon by a quick survey of signals status. Found a false red
at signal BH caused by detector fault on BB5. The board is behind a few coils
of wires and when I pressed my meter probe to read voltage the fault LED went
out. Pushing a single probe at various pressure can cause the fault to come
and go. Conclusion: failed solder joint. I don't have a replacement board
handy so I shoved it hard enough to make the fault LED go dark and left it for
follow-up later.

Later in the evening, just before the board meeting, I was told of a false red
at signal BG during public runs on Sunday that cleared up later in the day. I
think it is likely caused by a detector fault in BB6, because BB5 and BB6 are
on the same detector board.

During my sunset tour I saw two other problems: red/green power leakage on GG
and a failed green output terminal on BFA driver board. Both issues disappeared
later but I have proof they happened at one point!

![Signal GG green leak](./20261207_gg_green_leak.jpg)

After the sun had set I put Chessie away and pulled out SF163 for its
monthly checkup. It needed a lot more battery water this month for whatever
reason, hope that is not a bad sign. Asked Burden for a refill on RO DI water
as the jug is getting low. Everything else looked fine on SF163.

---

## Thursday 2026/12/3

* 7.5 hours today, 808 hours this track year.

Signals work day with track cleanup and earthmoving detours.

#### 7:30AM - 1:00PM (5.5 hours)

Another round of rain means another round of shoveling dirt that has washed on
to the track along Crystal Springs. It wasn't too bad this time, though. My
guess is that the previous rain washed down dirt that has built up for months
and this rain only washed whatever had built up since that rain. Anyway, some
squirrels lost their prime real estate again.

While pulling Chessie out for work I noticed AB showed yellow and ACA showed
green. Walked a bit to see BA shows red/yellow so ACA should be yellow, too!
Opened up panel A for a quick look, ACA yellow-in terminal is empty. There
should be a wire connecting AB yellow-in to ACA yellow-in so they both turn
yellow when BAA is red. Either that wire was dislodged or it never existed.
Unfortunately there's a huge mess of wires between me and that terminal and I
foresee a high risk of dislodging some other wire should I attempt it. I
decided not to do so today, maybe later.

While heading out to west side to plug some squirrel holes, I tested LSM3 pole
button (mainline/Bagley) and saw the corresponding signal LJ did not respond.
Opened the position sensing switch enclosure and measured ~4V across micro
switch terminals regardless of whether it was pressed, implying the switch had
failed in a state that was neither fully open nor fully closed. Replaced the
switch and now LJ reacts to LSM3 state.

Coming back to east end, a similiar thing happened at ASM1 (mainline/yard at
Disney crossing) and the position sensing switch enclosure was packed so I had
to clean it before I could measure voltage. After cleaning, voltage seemed fine
so I hope cleaning is all it needed.

Circling around again, found Nelson setting up to work on ESM3 (main/station 2)
so I joined effort to rework the switch. There are no longer cotter pins that
might prematurely stop switch motor, and the limit switches have been moved
back to allow the arms to throw all the way.

![Nelson working on ESM3](./20261203_nelson_esm3.jpg)

After the ESM3 crew departed, I cleaned out ESM2 (main/station 1) as well. Then
I applied PB Blaster liberally in anticipation it'll need similar work in the
not so distant future.

Then I went up to N&W signal GG and tried to understand why it's been
turning red late. Traced it down to a bad bond wire. As I was finishing repair
I saw Ronne and Cammarata arriving to play with Gold Rusher. I want to watch!

#### 4:00PM - 6:00PM (2 hours)

After the Gold Rusher session ended, I went back to signals work with focus
on GSM1 (Disney tunnel vs. No. 8 barn) which has been erratic. Since it was
intermittent, it's been hard to decisively say if it's the motor, the pole
button, the switch motor board, or something else. Today's breakthrough was
when the switch failed to throw, I tapped on the switch motor board and that
caused the switch to throw. In my book this pretty conclusively points the
finger at the board.

Took tape measure out to see if Streit trolley might fit in Richardson.
Found no obvious deal-breakers but not a conclusive yes, either. It's going
to be a tight fit if it even works.

---

## Sunday 2026/11/29

* 6 hours today, 800.5 hours this track year.

Sunday public run operations and CN2002 air repair.

#### 7:45AM - 1:45PM (6 hours)

Started the morning with signals verification lap and I'm glad I had my tools
with me because KCA false red was back! I was able to pinpoint it to a failed
bond wire, whose associated rail joint had some partial conductivity explaining
why this false red likes to play hide and seek. Thanks to this repair, all
signals on the public run route was fully functional as of start of operations.

Which, sadly, didn't last. A locomotive derailed at the Nelson tunnel exit,
blocking both main and track 2 until it could be put back on the track. We
watched multiple trains go by, hoping to pick up hints on what might have
happened.

![Waiting for next train to go through problematic switch](./20261129_waiting_for_next_train.jpg)

A similar thing happened earlier this month and it's infrequent
enough we only had competing hypothesis and no good reliable way to test it.
And since this switch is really old (it was stamped with '96 as year of
manufacture) any attempts at repair will risk breaking something else as we go
in. This is an important switch and thus its unreliability will be a persistent
thorn in our sides until we can figure it out.

#### CN2002 air system repair (not club maintenance)

With no immediately actionable signals issues, after lunch I decided to pull
out CN2002 to address rest of the air leak issues found last Sunday. I stayed
on the radio just in case, but today's public run was adaquately staffed.

---

## Friday 2026/11/27

* 10 hours today, 794.5 hours this track year.

Signals work day with fixes in both train directions.

#### 7:00AM - 12:00PM (5 hours)

Started by visiting all the problems that cropped up on Sunday public run and
finding that none of them are present this morning. Bah! Well, the direction
switch is coming up so we ran January-June direction to find and fix problems.
Fixes included replacing a nonfunctional rail position sensing switch and
signal head driver boards with bad solder joints. Others will require more work
and have to be tackled later, such as failed underground wires off thankfully
not on main line.

#### 1:00PM - 6:00PM (5 hours)

After lunch break we returned to panel L to continue upgrade prep work there,
but first we found and fixed a problem caused by the incomplete work. Piping
KB3 detect through L was also the first time we successfully used the new opto
isolator board to do some end-to-end work. We want to do more but we found
that we are limited by the number of functional wires remaining. We will have
to pick and choose which ones to support.

Final fix of the day was BB GRed, which returned in the evening after being
shy earlier in the day. Traced the problem down to electrical contact between
the red LED and the face plate. The signal head enclosure has +5V relative to
panel B ground. I don't know where that power is coming from, but I know we
don't want it to dimly illuminate red. A bit of electrical tape fixed it,
though I could also have adjusted the mounting screw further back to pull the
PCB away from the faceplate.

I was feeling good  the night will end on that high note... but when I was
putting stuff away I found a non responsive pole switch. Sigh. At least it has
an adjacent twin that worked so I didn't have to walk far.

![Bresee barn pole switch unresponsive](./20261127_bresee_barn_pole_switch_nonresponsive.jpg)

---

## Sunday 2026/11/22

* 9 hours today, 784.5 hours this track year.

Sunday run ops hampered by air leaks.

#### 8:00AM - 5:00PM (9 hours)

Thought I'd run SF163 today but I downchecked it due to an air leak causing
excessive air compressor cycling. It's not any of the usual sources so I
started looking in other places and found bubbles coming out of the brake air
valves on the operator console.

![SF163 control panel air leaks](./20261122_sf163_control_panel_air_leaks.jpg)

Kristman called in Clark for reinforcement, who said those leaking valves were
fine ("that's nothing"!?) so he went through the air system and reseated many
connections. No smoking gun was found but at least the compressor cycle time
is more reasonable after the reseating exercise.

Since I downchecked SF163 for air leaks I thought I would bring out CN2002 and
it also chose today to fail the pressure test. I found several bubbling air
leaks. I doubt they were all new today but they did compound together today.

1. Air leak between box car and bench set was caused by a broken tab on the
bench car connector. Routine fix.
2. Air leak in barbed connector of box car air line Schrader valve could be
mitigated by a zip tie hose clamp, but not eliminated.
3. Air leak in flexible line between compressor tank and output manifold is
not something I knew how to fix offhand.
4. Air leak inside the compressor housing, with hissing noise volume inversely
proportional to pressure (silent at full pressure, and gets louder as
pressure drops) is a complete mystery.

![CN2002 box car air line leak](./20261122_cn2002_rear_connector_air_leaks.jpg)

![CN2002 air compressor leak](./20261122_cn2002_ryobi_air_compressor_flex_fitting_leak.jpg)

One thing is clear: CN2002 is not pulling public today.

With both locomotives offline for air issues, I went and helped out Sunday
operations in various roles other than locomotive engineer.

---

## Saturday 2026/11/21

* 7.5 hours today, 775.5 hours this track year.

Signals & Shovels.

#### 7:00AM - 2:30PM (7.5 hours)

Big rainstorm! Arrived preparing to jump on a whole mess of serious signals
issues but there were delightfully few of them. Just luck today? Or are we
finally starting to see payoff from all the work trying to improve weather
resistance? We'll know soon... more rain coming.

Panel W had no power and we had to reset the GFI at the outlet by the kitchen
behind the drinking fountain. A totally obvious place to look. (Sarcasm)

GSM1 was only intermittently responsive. It's not bouncing back and forth
like it used to so the switch motor board replacement seems to be holding.
But clearly something else is wrong.

Took a look at signal BB GRed. There's voltage on red out wire even when
there's no detect in to ask for that. Something weird is happening, more
experiments later.

Even though signals were in surprisingly good shape, the rest of the club
was not. We had to dig track out from under a mound of dirt that had
collapsed and washed over it. We had rocks all around the track. We had
leaves and pine needles washed into switches. It was a mess that needed
cleaning up.

![Buried track](./20261121_buried_track.jpg)

---

## Monday 2026/11/16

* 4 hours today, 768 hours this track year.

Signals & Squirrels.

#### 2:00PM - 6:00PM (4 hours)

Continued digging out western signal bridge in preparation for retaining wall.
Brought the dirt over to west end of O'Brien-Moore bridge to rebuild eroded
landscape. Did the same for dirt someone had dumped in the driveway, now
theyr're on the hillside as well. Squirrel tunneling has also undermined the
bridge at Akins switchback. Harper and I tried to shore things up but this
needs a lot more attention.

While scouting potential power paths for a dwarf signal at pit entrance, Harper
encountered some badly corroded wire nuts and things just fell apart. Most of
the wires just needed to be trimmed a few inches, but the black wire had
almost fourteen inches of flaky green powdery bits of copper before I found
something structurally sound enough to fasten to. Yikes! We got signal GG back
online after sunset.

![Harper vault cleanup](./20261116_harper_vault_cleanup.jpg)

---

## Sunday 2026/11/15

* 9 hours today, 764 hours this track year.

Disney Sunday public run day.

#### 8:00AM - 5:00PM (9 hours)

Arrived to find signals on but nobody on track. Time for the usual panel-
opening ritual which found panel C NT to be continually resetting. I thought
we cured this by moving damp dirt off the tracks but apparently I thought
wrong.

Signals verification lap found an issue with ESM3 so we cleaned it out and
applied graphite lubricant. Seems OK... for now.

While working on ESM3 we opened up panel E for access to the test button and
saw the NT countdown timer was at 42 minutes. It should be at 120 because
Chessie just rolled over the block. But nothing would reset that timer, not
the track and not the remote control button. Feels like whatever was happening
at P yesterday is happening at E now.

Noticed that whoever put SF163 away forgot to put down the conductor's seat so
the seat back I just replaced is broken again. Grumpy.

Floated around various tasks during run day, including a noon shift at east
gate so Campbell can go sit for a while and get lunch. Plus my November check
of fire extinguishers.

No need to pull Sankey out today because we had real steam locomotives running
on track today. Always a good thing.

---

## Saturday 2026/11/14

* 10 hours today, 755 hours this track year.

Signals work day during official club monthly work day.

#### 8:00AM - 6:00PM (10 hours)

Started the day with my show-and-tell with reed switch sold for home security
system window sensors. Michael thinks it looks promising, let's keep an eye
open for good field trial opportunities.

Work day was greeted by the twitching GSM1, so we took it as an omen to replace
its switch motor board with another. It stopped twitching, but we'll need to
keep an eye on it.

Next stop on the way out is the switch to valley division... it wasn't always
working. Looking in panel I we saw it is an unique motor board with additional
circuitry for the automatic switch to mainline. We have no replacements if it
should go bad, not a great position to be in.

Bagley siding switch moves but does not always indicate correctly. Position
sensing microswitch enclosure is dirty and the switch is rusted out. Maybe we
want that reed switch sooner rather than later.

I got an introduction to the full sized railroad signals in the showcase
garden area. It's weird to see tiny proto boards connected to beefy industrial
equipment. One side is controlled by unplugging from a socket, the other side
has an actual power switch.

Disney crossing bell disassembled, cleaned, and reassembled so now it rings
as intended. Also re-fastened the railroad crossing sign as well.

Signal WB false red quickly traced to a bad track resistor, routine replacement
followed and WB is back again.

RFA/B is also not indicating correctly even after cleaning and adjustment. Not
on mainline (unlike Bagley siding) so a better reed switch field test
candidate.

"Oh let's hook up panel P NT. It should be quick." It was not. There's some
electrical path we couldn't figure out. The NT track blocks aren't really open
circuits when there's no train over it, so the timer board logic is stuck and
never resets the timer. Maybe it'll do so after the timer expires but we can't
renew the timer in this state. Mitigation: since the tracks aren't working
anyway, we leave then disconnected so at least the maintenance bay button can
reset the timer.

Finished the day by putting the flash relay on signal ACB so AC can show red
and blinking-red when the adjacent switch is set to go into the narrow gauge
barn.

I went to LB+LC driver board to check its current draw on yellow-in port. I
thought it was 0.890A which is way too much! Turns out it's just 0.890mA
which is fine and doesn't explain driver board failure.

---

## Tuesday 2026/11/10

* 9.5 hours today, 745 hours this track year.

Signals work day.

#### 8:00AM - 12:30PM (4.5 hours)

Started by replacing the power board in panel B. It's a hairy nest of wires in
there but it seems like we didn't break anything doing it. C was then turned
back on "Auto" mode. Later in the afternoon NT ring shut down and I was able to
verify B and C both turned off as expected. Pushed the button in Sherwood
station (panel E) and they all came on.

Took a look at the loose rail in Phil West track 7. We'll need a few things
from Home Depot before we can tackle this job.

GSM1 is still doing its weird twitch but, since it's switching reliably today,
we'll leave it. We've got enough to do today.

Signal RF was occasionally not showing correctly due to RSM2 position sensing
micro switch not responding to rail switch movement. Opened up the enclosure to
find a big mess as expected. After cleaning it up RF indicated properly, but
RSM2 was not acting right. It's doing the bounce thing it did before. Motor
driver board ref F supposedly have a fix. We'll see.

Made some progress in panel L ESP32 upgrade prep with the new opto isolator
board. We had to sort out two bundles of wires and find an unused one we can
use as reference for panel K signal ground. Then we got three good signals
getting sent across before brain performance went downhill. Lunchtime!

#### 1:30PM - 6:30PM (5 hours)

Stopped by Home Depot on the way home so we could get started on Phil West
track 7 work. The very first Tapcon screw snapped its head so we're not
terribly confident this particular job will hold up. But it's what we have
today so let's see how it holds up. If it does, no need to devise another plan.

Went over to east gate and looked at the full sized crossing. It lights up and
rings bell just fine. The lights don't alternate regularly and we can hear the
clicks hinting at a mechanical switching mechanism. Maybe project for another
day.

After Strawn departed I returned to digging out the western signal bridge by
panel M. I moved two gondola loads worth of dirt today, which is overall number
4 and 5 for this project. I hit concrete on #4, and #5 lets us see the shape of
the concrete base. Probably need at least one or two more before we can shore
up this hillside.

![Signal bridge concrete base](./20261110_signal_bridge_concrete_base.jpg)

Those two gondolas of dirt went into squirrel holes, remainder spread over
downhill side of Akins hoping to replace erosion in that area.

Final lap around the track found LB and LC showing false yellow again. Probed
panel K driver board and saw the same problem as before: KB red out is logical
low but the driver output is logical high. Will ask Brock before moving to yet
another driver board I/O pairing.

---

## Sunday 2026/11/08

* 9.5 hours today, 735.5 hours this track year.

Sunday public run operations.

#### 8:00AM - 5:30PM (9.5 hours)

Morning signals check found no new issues, and thankfully it stayed that way.
Pulled out Sankey so guests can see a steam locomotive. When 10AM rolled
around there were only two trains out so I pulled CN2002 out of the barn for
a third option if needed. It turned out we didn't have enough people to run
three trains anyway so CN2002 sat looking pretty in the station. I ended up
conducting SF657 for several laps. Since we only had two trains we ran well
past 3PM to give rides to everyone who were in the gate by 3PM. And after
they were done... I got to put CN2002, Chessie and Sankey back in their
storage tracks.

![CN2002 refueling for a day's run](./20261108_cn2002_refueling.jpg)

---

## Saturday 2026/11/07

* 3 hours today, 726 hours this track year.

RailGiants event.

#### 8:00AM - 11:00AM (3 hours)

Arrived to set up SF163 to give rides at today's event, then brought out
Chessie to check signals status. Found panel B failed to power up, diagnosed
to power board not closing the AC circuit in response to NT signal nor manual
override switch. Pulled the wires out of terminals and connected them together
with a Wago connector so panel B is on all the time. Since B and C are very
closely linked, went and flipped panel C to be always-on until we can replace
panel B power board.

Found no other signals issues, and we had so many steam locomotives today
giving rides we ended up not needing SF163 at all. This is my ideal scenario:
so many steamers we don't need the electric.

At the end of the event I put SF163 away.

#### Other

Since I had no steamer to give rides and we didn't need the electric, Strawn
and I ended up working on Sankey for the rest of the day. We got the water tank
out of the tender for cleaning. The steam injector outlet is completely
plugged. I thought it was deliberately plugged but others present think it is
hard water buildup. Either way, we had to slice open the silicone seal to get
inside so it can be cleaned. There's a lot of rust in the space between the
tank and the tender, that should be removed and repainted before Sankey is put
back together.

![Sankey water tank lifted and opened](./20261107_sankey_water_tank.jpg)

---

## Tuesday 2026/11/03

* 9 hours today, 723 hours this track year.

Signals work day.

#### 8:00AM - 11:30AM (3.5 hours)

Started the day with installing replacement for HFB lens that has gone missing.

Next is ESM3 which required a cleaning of motor mechanism and replacement of
switch position sensing micro switch. It's a recurring issue that can be traced
to the fact water flows into this area and pools, bringing debris that jams up
mechanical components and corrodes parts that were not designed to handle water
exposure. In the short term we have to keep replacing these bits. In the medium
term better water drainage should help. In the long term I want to replace all
these components with waterproof equivalents.

While verifying ESM3 behavior we opened up panel E and found an ant infestation
requiring some chemical warfare. Harper noticed a large amount were hiding
between the two back-to-back boxes so they got sprayed too.

Then over to panel A for two AC circuit projects with McMurray: one restore
wires knocked loose from a wire nut, and the other retracing power path
connecting panels A+B+C to Inchberg.

Next work item was signal BD whose red has gone dark. Vault immediately
adjacent was cleaned out, and wire traced back to the next vault towards panel
B. There were a set of wire nut connections inside this vault and the red wire
is visibly degraded. At the wire nut, the red wire has disintegrated into
powder. About 6 inches back, the wire was mostly solid but strands are easily
broken. I had to cut about a foot before I got usable wire. These were
reconnected with fresh wire nuts filled with conductive grease to keep out
water, backed up by a wrap of electrical tape.

#### 12:30PM - 6:00PM (5.5 hours)

After lunch break Strawn and I commenced panel R upgrade to latest generation
of block detector and signal head driver boards. In parallel, Harper worked on
position sensing switch wiring to enable signal ACB. I got to move a lot of
wires around, some of which weren't in the best shape so they had to be fixed
before continuing.

![Frayed insulation in panel R wire](./20261103_frayed_wire_insulation.jpg)

This panel also had a bad ant infestation. Between panel E and R we used up
a lot or Raid and breathing the poisonous fumes afterwards probably took some
time off my lifespan.

We got the detector blocks and signal heads working and superficially tested
before Strawn had to leave. After that I continued working to connect
cross-panel communication wiring. These are difficult to test by myself so
they'll get tested later.

But on paper, panel R is back up and running at feature parity with its
pre-upgrade state this morning. The caveat is because RSM2 sensing switch is
not operating reliably, but that's not an upgrade issue. And we are missing
three driver board output wires, which meant they never worked before and thus
the counterpart input wires can wait for another day.

---

## Monday 2026/11/02

* 3 hours today, 714 hours this track year.

SF163 maintenance.

#### 3:00PM - 6:00PM (3 hours)

SF163 maintenance session before monthly board meeting.

* Brought my CRC battery cleaner spray to neutralize bits of battery acid that
has seeped out and corroding its terminals.

Before:

![Battery terminal corrosion](./20261006_battery_terminal_before.jpg)

After:

![Battery terminal corrosion cleaned](./20261103_battery_terminal_after.jpg)

* Topped off battery water level.
* Inspected air compressor filter and it doesn't look too bad.
* No charred wires or melted parts that indicate electrical component failure.
* Axle #3 is still the only dry axle. Axles #1, #2, and #4 continue to show
evidence of small amounts of gearbox lubricant seeping out.
* "Rattling chain" noise reported from yesterday's run pinpointed to the
locomotive brake mechanism, whose parts just dangle when released. The geometry
is such that the noise is only heard loudly when moving in reverse.
* Use damp cloth to wipe off muddy footprints from Sunday's rainy session.
* Conductor's chair mounting bolts tightened and the broken back swapped with
one from a currently offline caboose.

---

## Sunday 2026/11/01

* 9 hours today, 711 hours this track year.

Sunday public run + signals.

#### 8:00AM - 5:00PM (9 hours)

Sunday miscellaneous tasks support crew. Started with signals verification
finding erratic GSM1 and panel M false reds returned. Also restock beverage
refrigerator, emergency power disconnect for ESM2, etc. Rained out for about
30-45 minutes but tracks dried up quickly enough I didn't need to deploy my
sander.

After public run wrapped up I connected the new iteration of detector board
to panel M detector blocks and no joy: it still shows fault.

---

## Tuesday 2026/10/27

* 4 hours today, 702 hours this track year.

Bench car reassembly, track fixes, and signals

#### 8:00AM - 12:00PM (4 hours)

During Fall Meet our guests can help themselves to club owned bench cars to
carry people around. A side effect is our Sunday public run bench car sets get
scrambled up. Harper and I got them all put back together. Guests tend not to
use the air brakes, which meant those lines are usually dangling around and at
risk of damage. Fortunately they look fine, and none of them have disappeared.
The final exam will be Sunday morning when they are pressure tested.

When I arrived the signals were on but there was nobody else. I walked around
and saw NT counts on panel P and C. Panel C seems to be the most problematic
one with constant resetting. Harper decided damp dirt under the track is the
culprit and cleaning them out did stop the counter reset so I guess that's
good? Panel P NT might need the same treatment soon.

Yesterday I noticed the east end of Bowlus had a joiner plate with both bolts
missing from one side, which leaves the track flapping. There was also a dip
that threatened to derail trains going over it. Harper handled majority of
fixing while I was a minor assistant.

After lunch Harper started running a new conduit for narrow gauge barn switch.
I passed on helping and went to fill in a fresh squirrel hole before heading
home to rest.

---

## Monday 2026/10/26

* 3.5 hours today, 698 hours this track year.

Signals and squirrels.

#### 2:30PM - 6:00PM (3.5 hours)

I arrived hoping to perform a test with malfunctioning panel M, swap out its
detector with both older and newer types to see if they share the same issue.
We didn't want to do it during the meet because of risk of breaking something
else, but I arrived to see panel M signals working correctly. Our current
hypothesis says it's the damp soil after rain and if so the ground dried out
enough to make the symptoms disappear. We'll have to continue after the next
rain.

Since I was here anyway I first performed a survey lap to see if there were
any other signals issues. After they were logged, I thought the drying ground
is a good opportunity to move another gondola (or three) of dirt. This time
taking from the buildup near western signal bridge to the west end of O'Brien
Moore bridge.

---

## Sunday 2026/10/25

* 2 hours today, 694.5 hours this track year.

Taking Strawn's entrance gate shift.

#### 7:00AM - 9:00AM (2 hours)

Strawn was not feeling well so I took over his morning shift at the entrance
gate. Getting up early to arrive by 7AM is not something I would have done
by choice! It was also very cold at the booth so I was very eager to go get
hot food and coffee when the shift was over.

---

## Friday 2026/10/23

* 7 hours today, 692.5 hours this track year.

Frantic signals repairs before bulk of Fall Meet guests arrive.

#### 8:00AM - 12:30PM (4.5 hours)

Threat of rain (and a bit of actual rain) kept majority of our Fall Meet guests
away and that is good news for signals: we have some elbow room to make fixes
before everyone shows up.

Also good news: signal head HC started indicating correctly. We'll keep an eye
on it over the weekend and be ready to jump on it as needed.

IC didn't start working better, though, and this is a signal whose malfunction
could lead to head-on collisions so this was definitely the red alert work item
of the day. It wasn't just the micro switch that was bad, some of the wiring
and crimp connectors had to be redone as well for reliable operation.

Also very important was the Minden siding switch HS1, because that is around a
blind corner and steam locomotives do use that location to top off water. We
need the preceding signal HFA/B to warn incoming locomotives with red/yellow
if that switch was thrown.

A quick verification lap confirmed everything looked good beyond panel M. Time
to get some food in the belly then let's jump on that.

#### 1:30PM - 4:00PM (2.5 hours)

Spent the afternoon struggling to understand why panel M block detectors show
fault even though all the track voltages are within proper range. Eventually
pinned blame on an unexpected path for current to flow, aided by the damp soil
after rain. But exactly what power, and going where, remains mysterious.

Like I told people later: we never did figure out what it IS, but we did find
many things it was NOT. And that's still progress.

---

## Thursday 2026/10/22

* 6.5 hours today, 685.5 hours this track year.

Signal head cleaning service + situation survey.

#### 12:30PM - 7:00PM (6.5 hours)

I arrived just after a rainstorm to see what has gone haywire. There were many
small issues but I found two big ones: signal heads HC and IC were not
indicating correctly and these are important switches we need to work for the
upcoming Fall Meet. I had a shop vac and compressed air with me so it was
pretty quick to give those position sensors a quick clenaing. Better, but not
quite good enough. This will need more work.

I had the vacuum and the air compressor because another goal of today's visit
was a cosmetic appearance cleaning pass. First the shop vac for big clumps of
dirt tangled in spider webs, then a damp towel to wipe off bird poop and any
remaining residue, and a stream of compressed air to clean out details.

---

## Sunday 2026/10/18

* 9 hours today, 679 hours this track year.

Disney Sunday

#### 8:00AM - 5:00PM (9 hours)

Started the morning by pulling CN2002 out of the barn for a little bit of
exercise, starting with a trip down to Valley Division to replace a screw on
signal head SA. When replacing it with a side marker LED faceplate, I managed
to lose a faceplate screw. (It was in my small magnetic parts tray and I
unintentionally bumped it on its lip turning it into a catapult.)

No running public with CN2002 today as there were enough trains. We had SF163,
UP1989, SPSF, and Fuad's engine all pulling bench car sets. I also lacked the
Ryobi battery necessary to run the air compressor for air brakes. Which meant
CN2002 will be on show-and-display. To put on a good show and display, I pulled
out my pile of microfiber towels and used the Alexander-designated paint care
product to shine things up.

![CN2002 on display](./20261018_cn2002_on_show.jpg)

Since I had my train cosmetic care kit out, I put away Alexander's CN2002
product and switched over to my own bottles to give SF163 its own glow-up
treatment.

I was the east gate person for about two hours in the afternoon, where I had
the chance to chat with other lovely Carolwood staff at the booth in between
making sure the track is cleared when a train comes through.

Plus random other miscellaneous tasks as part of being the Sunday crew. I was
busy enough I didn't have time to bring out Chessie or Sankey for display.
Silver brought out his Nickel Plate Road locomotive which tempted Murphy to
bring out his NS Dash-9 set but he did not. The biggest novelty show train is
Horgan's steam locomotive pulling his sete of passenger cars. Choo-choo is
always a crowd pleaser.

---

## Saturday 2026/10/17

* 10 hours today, 670 hours this track year.

Signals work day.

#### 8:00AM - 12:30PM (4.5 hours)

Started the day with the most important mainline impact: ESM2 position sensing
switch, which has been working intermittent for several weeks, got replaced.
This should resolve the misleadingly reported "can't select track 1" issue.

After that was done, we went back to paying panel P the attention it has long
been deprived of. Most important for a sense of completeness, Strawn and Harper
found the failed power wire for that seventh dwarf and ran a replacement so it
illuminates along with the rest. Working in parallel, Katz and I installed a
set of side marker LED modules to the maintenance bay dwarf using my 3D-printed
TPU ring. The inner diameter proved to be a tad too large, allowing the LED
modules to pop out. Putting a loop of electrical tape will allow this initial
field test to proceed. Next round will have TPU rings with a smaller inner
diameter.

#### 1:30PM - 7:00PM (5.5 hours)

Once all seven lights were illuminating, we turned our attention back to P NT.
The ancient NT board did not allow adjustment of timeout, so it was swapped out
with a newer board that did. Then, to trigger that timer, we connected the
mainteance bay button as well as the currently working NT track block located
on south track east of the driveway. Finally, the previously-nonworking NT
track block located on the north track west of the driveway got a look see. I
found two breaks in underground wiring that had allowed water to seep in and
corrode the wire to nothing. Cutting them out and splicing the remaining wires
together brought the NT block back.

![Compromised wire insulation](./20261017_broken_p_nt_block_wire_insulation.jpg)

Now trains exiting Phil West yard westbound will be sure to trigger the NT ring.

---

## Friday 2026/10/16

* 2 hours today, 660 hours this track year.

Dwarf signal remains stubborn.

#### 12:30PM - 2:30PM (2 hours)

I stopped in for a quick work session, hoping to bring that final seventh
yard dwarf back online. Replacing bulbs and a socket allowed me to get the
dwarf running on battery power, but it still needs a power feed to actually be
useful.

![Grumpy dwarf on battery power](./20261016_grumpy_dwarf_on_battery.jpg)

---

## Tuesday 2026/10/13

* 10 hours today, 658 hours this track year.

Signals work day.

#### 8:00AM - 12:00PM (4 hours)

Following up yard/Sutchville yard dwarf work, today we brought the associated
motor back online so now it is a motorized switch again. This is expected to be
useful at the upcoming Fall Meet. Remaining yard switches remain manually
operated and no visual indication beyond watching the points. We won't have
time to do anything about that for this Fall Meet. Maybe the next one?

After that was up and running we revisited the crossover switch with my very
temporary zip-ties. Repositioning the microswitch (required drilling several
new holes) brought it back to operating condition without any zip ties at all.

Panel S main control ESP32 was upgraded so it can participate in cross-panel
communications. This required some rewiring work because the new code moved
some wires around for no functional need.

#### 1:00PM - 7:00PM (6 hours)

Panel P has no contact with public route and thus has rarely been considered a
high priority. Today we pay attention! First job is to get it to rejoin the
timer ring. We had to patch a broken connection inside a vault but first we
had to find the buried vault!

Cleaning up the buried vault also allowed us to find wires associated with NT
block that had stopped working. More answers would have to wait for another
work day.

After Strawn departed, Harper and I focused on the Phil West yard ladder
track dwarf signals, the "Seven Dwarves". Many had burnt out light bulbs,
several had damaged microswitches that had to be replaced, and three had bad
power wires. We were able to fix two of the bad power wires, but one dwarf
is still broken. Getting six out of seven dwarves back online is a great start.

![Six out of seven dwarves back online](./20261013_six_out_of_seven_dwarves.jpg)

But that last one taunts me. I took out my frustrations by shoveling some dirt.

![Gondola of dirt](./20261013_gondola_of_dirt.jpg)

---

## Sunday 2026/10/11

* 2 hours today, 648 hours this track year.

Fire extinguisher check, squirrel war continues.

#### 5:00PM - 7:00PM (2 hours)

Public run cancelled so I went to check out the Galpin auto show instead.
Stopped by the club on the way home and performed my monthly fire extinguisher
check. After that, loaded up a gondola with Crystal Springs Drive dirt and
filled some squirrel holes alongside minor signals work.

---

## Saturday 2026/10/10

* 7 hours today, 646 hours this track year.

Signals work day.

#### 8:00AM - 12:00PM (4 hours)

Started by wrapping up a loose end from last time: the yard/Sutchville dwarf
now has a proper dwarf faceplate instead of a full size faceplate with the
bottom chopped by a band saw.

Then we moved to BSM5 which had lost all power, and traced the problem to
wires disintegrated inside a wire nut. Trimming wire to expose fresh conductor
brought the motor back.

While testing that fixed motor we noticed BH showing the intermittent false
red that has been haunting us for a while. This opportunity allowed us to go
chase down the bad bond wire and get it fixed hopefully once and for all.

Onward to panel S where we diagnosed the cross-panel communication issues
and decided S and R need to send reference ground from each other as the design
originally specified and not try to do anything fancy with shared grounds.
That's just not going to fly in the new world of regulated power supplies.

#### 1:00PM - 4:00PM (3 hours)

Panel S received the next iteration of block detector and signal driver boards,
now each with their own ESP32 brain and communicate with the main ESP32 via
serial link. This cuts down on the wiring within the panel and I hope it will
pan out as hoped.

Griped about enclosure for RSM2 and how it defeated several of the points of
putting position sensing microswitch inside an enclosure. Why go through all
this effort just to expose it to the environment?

![RSM2 exposed even while enclosed](./20261010_rsm2_enclosure.jpg)

After Strawn departed I continued working on issues I found. False red on
KD and KEA traced to a bad bond wire that was replaced. Also found a bad
crossover signal head that was not indicating rail switch position reliably.
I could make it a bit better with zip-ties but that's still not a proper fix.

---

## Thursday 2026/10/8

* 9.5 hours today, 639 hours this track year.

Signals work day.

#### 8:00AM - 1:30PM (5.5 hours)

Started the day reviving the dwarf signal indicating yard vs. Sutchville.
How old was the old equipment? We found LEDs instead of incadescent bulbs so
they're not that old... but the LEDs were mounted in wood. Who needs circuit
boards when you have wood?

![Signal head LEDs mounted in wood](./20261008_dwarf_led_wood_circuit_board.jpg)

I didn't have a dwarf faceplate ready but I did have a B signal head with the
big side plates. In order to make things fit I trimmed the bottom part short
with a band saw so that plate will fit in a dwarf position allowing us to
deploy commodity side marker LED modules on this dwarf.

Once that was done we split up. I went up to fix the switch motor controlling
mainline/Akins while the rest worked on panel S NT. Fortunately my part only
needed a little cleaning then I started working on putting a switchmode power
supply in panel S. This took most of the day to figure out.

#### 2:30PM - 6:30PM (4 hours)

After lunch break I had fuel for my brain to wrap up the power supply upgrade.
While I was doing this Strawn went over to panel J to play with the NT block
and we found out the current generation switch motor boards can completely
freak out flipping the motor back and forth in the presence of power issues we
are still struggling to understand. We suspect this episode was triggered by
a regulated power supply interacts with a linear power supply via NT ring.
No good! And this means until we understand what's going on, we shouldn't
bring panel S NT block back online either. Sucks.

After I verified basic panel S functionality after the power supply upgrade,
I pulled out the old giant transformer. Since it was held with nuts on the rear
panel this meant dropping the entier panel to access those nuts. Not pleasant
but not as bad as I thought it might have been.

The problems didn't come up until I looked at cross-panel communication. The
ground reference has changed with the switchmode power supply so I disconnected
wires to panel R until we can understand what's going on.

The day ended with a bit of humor mirroring the morning's wood circuit board:
some old signals components were found buried in the dirt adjacent to the
siding resurrection project.

![Old signals encrusted in dirt](./20261008_ancient_mud_encrusted_siding_signals.jpg)

We're not going to be able to use... whatever this was.

![Old signal component encrusted in mud](./20261008_ancient_mud_encrusted_siding_signals_closeup.jpg)

---

## Monday 2026/10/5

* 3 hours today, 629.5 hours this track year.

SF163 maintenance.

#### 3:30PM - 6:30PM (3 hours)

Arrived in the afternoon to go through my normal routine before the monthly
board meeting: make sure SF163 is in tip top shape. The primary task was to
make sure the battery water is topped up. There was a broken chain on the
riding car lid that I had to repair by removing the broken link and hook up
the next link down.

![SF163 broken chain](./20261005_sf163_broken_lid_chain.jpg)

The positive (front) terminal on the rearmost battery is concerning. I thought
I cleaned off all the seeped-out acid but the terminal has continued to
corrode. I need to dig up my battery acid neutralizer spray and hit it next
month.

There's been conversation of having replacement gearmotors on stock at the club
for their eventual replacement. I asked how they've been failing in the past
and learned it was because the lubricant leaked out. Curiously, the gearbox has
neither an oil drain plug or an oil fill plug, meaning there's not really
anything we can do make sure the gearbox doesn't dry out. This seems like a
less than optimal design!

I looked from underneath the locomotive with an eye on lubrication. I can see a
thin ring of shiny liquid at the gearbox seal and the axle shaft is dirty from
dust sticking to a thin film of oil. This was visible to varying degree on the
first, second, and fourth axles.

![SF163 dirty oily fourth axle](./20261005_sf163_oily_fourth_axle.jpg)

The third axle looks dry and there's no gunk accumulation.

![SF163 clean third axle](./20261005_sf163_clean_third_axle.jpg)

Without an oil level check or a fill plug, there's nothing I can do for
the other three axles. I don't particulary enjoy that feeling, but oh well.

To make myself feel better, I pulled out the cosmetic maintenance kit and made
SF163 look pretty. I am not happy someone put her away with a big glop of bird
poop on the roof. It's gone now.

---

## Saturday 2026/10/3

* 4 hours today, 626.5 hours this track year.

#### 8:00AM - 12:00AM (4 hours)

Joined meeting at panel A with Strawn and Brock on what we would like panel A
to become in the future. I'm usually more focused on immediate problems and
this was a change of pace. I found myself feeling impatient with discussions
about far off dreams when we have mainline problems to fix. It didn't help that
the long term problems I personally want to fix (switch NT ring to wireless)
was shot down. On the upside, I asked why the layout is so focused on toggle
buttons to switch between state instead of buttons that let the user command a
desired state and there didn't seem to be any reason why not. Might be worth
chasing down in the near future to solve some immediate problems.

#### Signals electronics work afternoon (0 hours)

After lunch we continued working on next iteration of signals electronics in
Strawn's air conditioned home instead of heat wave outdoors. We switched in and
out of signals too often for me to know how many work hours I should claim so
I'm not going to claim any for this session.
