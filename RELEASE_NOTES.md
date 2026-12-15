Subscriptions, bundles and order changes ship correctly; new settings stay off until you turn them on.

- **Skip test orders.** Test orders, and orders marked as a test, are not sent to Sendcloud.
- **Separate order schedule.** An order that ships on its own schedule waits until its invoice is paid and nothing is overdue.
- **Plan on the packing slip.** A subscription item shows its plan, in the customer's language.
- **Bundle components.** A bundle is listed as one line per component, with that component's share of the price.
- **Shipment notification.** The customer is notified when a label creates the shipment.
- **Keep the order in sync.** Until there is a label, changes to items, quantities or the address update the same Sendcloud order, and it is removed when nothing is left to ship.
- **Delivered quantities.** When two status updates for one parcel overlap, the app writes the delivered quantities again so they are not cleared.
- **Canceled orders.** A canceled order is never sent to Sendcloud.
- **Customer language.** Product and variant names use the customer's language.
- **Bundle shipments.** A bundle is shipped per component, so Swell can mark the order delivered.
- **Canceled label.** After a label is canceled, Check and send and Send to Sendcloud create a new Sendcloud order.
- **Send to Sendcloud.** Send to Sendcloud is a deliberate override: it skips the invoice hold and leaves a note.
