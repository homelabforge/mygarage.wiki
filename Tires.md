# Tires

Track tires per wheel position, log tread and pressure readings over time, and
let MyGarage warn you before a tire gets dangerously low.

Find it on the vehicle detail page, **Tires** tab.

---

## The Idea

A tire is tracked per **position**, not as a loose part. Each vehicle can hold
five: **FL**, **FR**, **RL**, **RR**, and **SPARE**. You record what is mounted
at each position, then add a reading whenever you check them. Readings build a
history you can open from the tire card, and they let MyGarage project when the
tire will reach its wear limit.

---

## Adding a Tire

1. Open the vehicle, go to **Tires**
2. Click **Add**, pick the position
3. Fill in what you know:
   - **Brand**, **Model**, **Size** (e.g. `265/70R17`)
   - **DOT code** - the date code from the sidewall
   - **Tread depth** - in your own tread unit, millimetres or thirty-seconds
     of an inch
   - **Pressure** - in your own pressure unit, PSI, kPa or bar
   - **Minimum tread** - the depth that counts as worn out, `2.0` mm by
     default, shown in your own unit
   - **Notes**

Only the position is required. Everything else can be filled in later.

Add and Edit are separate actions, so opening a tire to check it will never
overwrite what you already entered.

---

## Recording Readings

A reading is a dated tread measurement, kept as history rather than replacing
the last one.

1. On the tire, choose **Log Reading**
2. Enter the **date**, then a **tread depth**, a **pressure**, or both.
   The **odometer** is optional.

A reading needs at least one measurement, but it does not matter which. If you
are watching a slow leak and own no tread gauge, log the pressure on its own; a
reading with no tread leaves the tire's recorded tread alone rather than
erasing it.

Every field is entered in your own units. See [Units](Units) for how to set
them.

Backdated readings are safe: entering a reading from three months ago will not
overwrite a newer measurement.

---

## Viewing the History

**Click a tire card** to open its readings, newest first, with the tread,
pressure and odometer recorded each time and any note you left. Values are shown
in your own units, so the history always agrees with the card it came from.

Editing the tire and logging a reading still work from their own buttons on the
card.

---

## Wear Projection

Once a tire has **two readings that each carry both a tread depth and an
odometer**, MyGarage works out the wear rate and estimates:

- how much distance is left before the tire reaches its minimum tread
- roughly when that will happen

One reading is not enough, because there is no rate to measure yet. Neither are
two readings with no odometer on them: the projection is distance-based, so
without an odometer on both there is nothing to measure the wear against and the
estimate stays blank. If your **Wear Estimate** never fills in, that is almost
always the reason.

---

## Low-Tread Reminders

When a tire's current tread drops to or below its **minimum tread**, MyGarage
creates a reminder called **Tire tread low (FL)** for that position. It shows up
alongside your other reminders, so the calendar and your notification channels
pick it up with no extra setup.

Record a tread above the threshold, or replace the tire, and the reminder is
marked done on its own. Clearing the tread field does not: an unknown tread
leaves the reminder pending, because not having measured a tire is not the same
as having measured it and found it fine.

This is why the minimum tread value matters. The default of `2.0` mm is close to
the legal limit in many places; set it higher if you would rather replace early.

---

## Tips

- Record the **DOT code** when the tire is new. It is the only reliable way to
  tell a tire's age later, and it is much easier to read in a shop than in a
  driveway.
- Check all four at once and log all four readings. Uneven wear between
  positions is the signal worth catching, and you only see it if the readings
  share a date.
- Log the **odometer** with each reading. Distance-based projection is more
  useful than date-based for a vehicle that sits.
- Track the **spare**. It ages out on the DOT code even though the tread never
  moves.

---

## See Also

- [Managing Vehicles](Managing-Vehicles) - vehicle setup and settings
- [Service Visits](Service-Records) - rotations, mounting, and balancing costs
- [Analytics](Analytics) - where tire spending shows up
- [Units](Units) - choosing your tread and pressure units
