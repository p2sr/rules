### Portal Reloaded

#### General

All Portal Reloaded categories ban the `developer 1` command due to an unnatural
advantage it provides on some maps.

#### Timing

The singleplayer campaign is timed as follows:

- Timing begins on the tick the player gains control in the second map, on the
  `announcer1.Trigger` entity input.
- Alternatively, the Tube Ride Save can be used. In this case, timing starts on
  the `@wportal1.Open` entity input with an offset of 2394 ticks.
- Timing ends on the tick the player loses control when being sucked into the
  tube, on the `finale-finale_vc.Trigger` entity input.
- Alternatively, for the escape ending, timing ends on the tick when the
  elevator doors close, on the `finale-escape_ending.EnableRefire` entity input.

The cooperative campaign is timed as follows:

- Timing is determined using Blue's demos.
- Each level after the first begins timing when `svc_SetView` sets the view to
  player 1.
- Each level except the last ends timing when
  `NET_SignonState(SIGNONSTATE_CHANGELEVEL)` occurs.
- Timing for the run begins when Blue's final dispenser starts opening in Cube
  Logic, on the `dispenser_blue.SetAnimation(item_dropper_open)` entity input.
- Timing for the run ends when the final fade to black begins in Behind the
  Scenes, on the `start_final_cutscene.Trigger` entity input.

#### Categories
