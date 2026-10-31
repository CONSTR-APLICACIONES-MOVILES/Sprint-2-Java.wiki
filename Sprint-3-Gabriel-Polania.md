BQ 


| ID | Implemented by | Type | Business Question | Rationale |
|---|---|---|---|---|
| **BQ9** Changed | Gabriel Polania | **Type 3. Feature Analysis** | What percentage of all schedule slots in ParchApp originate from the Google Calendar import feature? | By analyzing the source of schedule slots stored in Firebase Firestore, ParchApp can measure how much users rely on Google Calendar integration compared with other methods of creating schedule blocks. It is Type 3 because it aggregates data across users to evaluate feature adoption and support product decisions regarding future improvements to Schedule. |

#### Data Source

The information is retrieved from Firebase Firestore, where schedule blocks are stored using the following structure:

`⁠schedules/{userId}/slots/{slotId}`

Each imported Google Calendar slot contains a field identifying its origin:

```json
{
  "source": "google_calendar",
  "title": "Team Meeting",
  "start": "Timestamp",
  "end": "Timestamp",
  "importedAt": "Timestamp"
}
```

The `source` field allows the system to distinguish Google Calendar slots from slots created through other mechanisms.


#### Query and Processing Strategy

The backend retrieves Schedule slot documents from Firestore, groups them by their source, and calculates the proportion originating from Google Calendar.

```javascript
const db = admin.firestore();

async function calculateBQ9() {
  const snapshot = await db.collectionGroup("slots").get();

  const scheduleSlots = snapshot.docs.filter(
    doc => doc.ref.parent.parent?.parent.id === "schedules"
  );

  const totalSlots = scheduleSlots.length;

  const googleSlots = scheduleSlots.filter(
    doc => doc.data().source === "google_calendar"
  ).length;

  const otherSlots = totalSlots - googleSlots;

  const percentage = totalSlots === 0
    ? 0
    : (googleSlots / totalSlots) * 100;

  return {
    totalSlots,
    googleSlots,
    otherSlots,
    percentage: Number(percentage.toFixed(2))
  };
}
```

**Calculation:**

Google Calendar Adoption (%) = (Google Calendar Slots / Total Schedule Slots) × 100

#### Expected Visualization

The result can be displayed in a Schedule Analytics section using:

- **Total Schedule Slots:** Total number of private schedule blocks.
- **Google Calendar Slots:** Number of slots imported from Google Calendar.
- **Other Slots:** Number of slots originating from other sources.
- **Google Calendar Adoption (%):** Percentage of all Schedule slots originating from Google Calendar.
- **Pie Chart:** Visual comparison of Google Calendar slots versus other schedule slots.

For example, if ParchApp contains 500 schedule slots and 350 originate from Google Calendar, the adoption percentage would be 70%.

*This example is illustrative and does not represent actual Firebase data.*

#### Expected Outcome

The application provides an aggregated view of the contribution of Google Calendar imports to the overall Schedule data. This allows the development team to evaluate the importance of Google Calendar integration, understand the composition of stored scheduling information, and prioritize improvements to the import and synchronization experience.

**Implementation status:** The current Firestore structure already identifies imported Google Calendar slots through the `source` field. The aggregated BQ9 query and its visualization are proposed extensions and must be implemented and validated before being reported as completed.