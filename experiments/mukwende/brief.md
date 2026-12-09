# Mukwende — every bag accounted for

## Problem and customer
Intercity coach passengers can lose luggage or have it handed to the wrong person. Bus operators are the prospective paying customers, but willingness to pay has not been established.

## Evidence and alternatives
- [Zimbabwe Now: reported bus luggage theft, 2026](https://zimbabwenow.co.zw/articles/24097/two-nabbed-over-us47k-bus-luggage-theft).
- [The Herald: lost luggage leaves travellers in tears](https://www.heraldonline.co.zw/lost-luggage-leaves-travellers-in-tears/).
- [CAG Tours terms](https://cagtours.co.zw/fees) describe luggage tags and passenger claim tags. [Inter Africa](https://interafrica.co.zw/express/) records excess bags on luggage tickets; [Timboon Coaches](https://timboon.org/) advertises luggage tracking.
- Differentiation hypothesis: a low-friction standalone digital handover check for operators without integrated ticketing. This is not an original tagging concept, nor an established local market gap.

## Demo
1. Open Check in and enter fictional passenger details, seat, bag type and colour.
2. Generate a unique bag ID, QR tag and separate four-digit demo claim code.
3. Download the bag tag or print the passenger copy. The QR encodes only the bag ID.
4. Open Collect and test a matching claim, incorrect code, unknown tag and an already collected bag.
5. Confirm handover for a matching claim and inspect updated manifest counts and status.

## Limits and future risks
Static single-page prototype, in-memory sample data only; refresh resets the demo. No real camera scanning, authenticated users, server, durable audit log or AWS resources. QR generation is local; one sample matrix was matched to an independent QR reference. The PIN is visible to the demo operator and is not a production security control. A matching claim code alone is not identity or ownership proof. Production needs trip-scoped identities, rate limits, offline synchronization, permissions, tamper-evident records, lost-ticket procedures, usable physical tags, privacy and operational validation.

## Validation questions
1. When did you last experience a missing or incorrectly released bag? What happened?
2. How do crews currently tag and release bags, and how long does this take?
3. Would a separate passenger code be convenient? What about passengers without smartphones?
4. Would this slow boarding or collection? What workflow would you change?
5. Would an operator pay per coach/month for fewer disputed handovers? How would they measure value?

## Checks
13 JavaScript logic/render smoke checks passed, including correct/incorrect claims, unknown tags, duplicate rejection, collection updates and screen rendering. One QR matrix matched an independent reference. Full interactive browser, physical QR scanning, printer and device testing not performed.
