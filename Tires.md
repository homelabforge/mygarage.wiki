# Tires

Track tires per wheel position, log tread readings over time, and let MyGarage
warn you before a tire gets dangerously low.

Find it on the vehicle detail page, **Tires** tab.

---

## The Idea

A tire is tracked per **position**, not as a loose part. Each vehicle can hold
five: **FL**, **FR**, **RL**, **RR**, and **SPARE**. You record what is mounted
at each position, then add a tread reading whenever you check them. Two or more
readings let MyGarage project when the tire will reach its wear limit.

---

## Adding a Tire

1. Open the vehicle, go to **Tires**
2. Click **Add**, pick the position
3. Fill in what you know:
   - **Brand**, **Model**, **Size** (e.g. `265/70R17`)
   - **DOT code** - the date code from the sidewall
   - **Tread depth** (mm)
   - **Pressure** (kPa or PSI, following your unit preference)
   - **Minimum tread** - the depth that counts as worn out, default `2.0` mm
   - **Notes**

Only the position is required. Everything else can be filled in later.

Add and Edit are separate actions, so opening a tire to check it will never
overwrite what you already entered.

---

## Recording Readings

A reading is a dated tread measurement, kept as history rather than replacing
the last one.

1. On the tire, choose **Add Reading**
2. Enter the **date**, **tread depth**, and optionally the **odometer** and
   **pressure**

Tread depth is entered in **millimetres** for everyone. Pressure and odometer
follow your unit preference.

Backdated readings are safe: entering a reading from three months ago will not
overwrite a newer measurement.

---

## Wear Projection

Once a tire has **two or more readings**, MyGarage works out the wear rate and
estimates:

- how much distance is left before the tire reaches its minimum tread
- roughly when that will happen

One reading is not enough - there is no rate to measure yet.

---

## Low-Tread Reminders

When a tire's current tread drops to or below its **minimum tread**, MyGarage
creates a reminder called **Tire tread low (FL)** for that position. It shows up
alongside your other reminders, so the calendar and your notification channels
pick it up with no extra setup.

Record a healthier tread, or replace the tire, and the reminder is marked done
on its own.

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
