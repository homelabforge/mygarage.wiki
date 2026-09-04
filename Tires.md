# Tires

Track tires per wheel position, log tread and pressure readings over time, and
let MyGarage warn you before a tire gets dangerously low.

Find it on the vehicle detail page, **Tires** tab.

---

## The Idea

A tire is a **thing you own**, and a position is somewhere it currently sits.
Those are separate facts, which is what changed in v3.3.0. Before, a tire *was*
its position, so a set of winters you owned but had not fitted could not be
recorded at all, and a rotation looked like four tires being edited.

A vehicle has five corners: **FL**, **FR**, **RL**, **RR** and **SPARE**. A tire
can be mounted at one of them, or sit **in storage** with no position at all.
Every time a tire goes on or comes off, MyGarage records a **mount period**, so a
tire's distance is the sum of the distance driven while it was actually on the
vehicle. Readings build a history you can open from the tire card, and they let
MyGarage project when the tire will reach its wear limit.

---

## Adding a Tire

1. Open the vehicle, go to **Tires**
2. Click **Add Tire**
3. Fill in what you know:
   - **Brand**, **Model**, **Size** (e.g. `265/70R17`)
   - **DOT code** - the date code from the sidewall
   - **Tread depth** - in your own tread unit, millimetres or thirty-seconds
     of an inch
   - **Pressure** - in your own pressure unit, PSI, kPa or bar
   - **Minimum tread** - the depth that counts as worn out, `2.0` mm by
     default, shown in your own unit
   - **Notes**
4. Either mount it at a corner, or leave it **In storage**

Nothing is required beyond the tire itself. A tire added without a position goes
to the **In storage** group, which is how you record a set you own but have not
fitted.

When you mount a tire, enter the **odometer now**. Without it the tire's distance
cannot be worked out, and the card will say so rather than guess.

Add and Edit are separate actions, so opening a tire to check it will never
overwrite what you already entered.

---

## Mounting, Rotating and Retiring

- **Mount** puts a stored tire on a corner and opens a mount period. Anything
  already there comes off first.
- **Dismount** takes it off. The tire keeps every reading and its history; it
  simply has no position.
- **Rotate** moves all four in one action. Pick a pattern: **Forward cross**
  (front-wheel drive), **Rearward cross** (rear- and four-wheel drive),
  **X-pattern**, or **Front to back**, which is what directional tires need.
- **Retire** is what replacing a worn tire means. The tire comes off for good and
  keeps every reading and mount period. **Delete**, in the edit drawer, destroys
  that history instead, and is meant for a tire entered by mistake.

## Tire Sets

Name a group, such as "Winter studded", and fit the whole group in one action.
Each tire goes back to the corner it was last on, and anything in the way comes
off. Deleting a set keeps the tires, it only ungroups them.

## Distance on Tire

The tire card shows **Distance on tire**, summed over the tire's mount periods
rather than taken from the odometer span. That matters if you run two sets: the
old calculation counted the distance driven on the other set as well.

When it cannot work the figure out, the card says which reading is missing rather
than showing a wrong number or a blank:

- *Not yet known: add an odometer to this tire's mount* - the mount has no
  opening odometer
- *Not recorded yet* - the tire has no mount periods
- *Spare, never rolled* - exactly what it says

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

Since v3.3.0 the wear rate is measured against the distance driven **on that
tire**, using its mount periods, rather than the whole odometer span between the
two readings. If you run two sets, the old calculation counted the distance
driven on the other set as well and over-stated how much life was left.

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
