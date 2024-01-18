**Description:** This is the main process of patient service, from booking to the final payment

**Flow Chart:**

```mermaid
flowchart TB
  A((Start)) --> B1[Patient books a visit]
  B1 --> B2{Booking\n accepted ?}
  B2 -- No --> B3[Send email to Patient\n to notify them]
  B3 --> Z1((End))
  B2 -- Yes --> B4[Send email to Patient\n to notify them]
  B4 --> C1[Patient goes to the clinic\n and meets the reception and\n pay the services]
  C1 --> C2[Receptionist create new invoice\n that charges those services]
  C2 --> C3[Patient meets doctor]
  C3 --> C4{More services\n eg: X-rays, CT scans, etc?}
  C4 -- Yes --> C5[Patient goes back to the receptionist\n to pay for more services]
  C5 --> C6[Receptionist update the invoice]
  C6 --> C7[Patient finishes the additional services]
  C7 --> C3
  C4 -- No --> D1[Doctor prescibes a list of medication\n that goes with the invoice\n and prints out the invoice\n and gives it to the patient]
  D1 --> D2[Patient goes home.\n This clinic does not sell medicines\n so the patient has to buy medication elsewhere]
  D2 --> Z2((End))

```