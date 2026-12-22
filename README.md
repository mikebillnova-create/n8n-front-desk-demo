# n8n front desk: missed calls, texts and web leads

[![Watch the 87-second recording](still.jpg)](https://mikebillnova-create.github.io/n8n-front-desk-demo/)

**[Watch the recording (87 seconds, no sound)](https://mikebillnova-create.github.io/n8n-front-desk-demo/)**. On the left you see n8n running the workflow. On the right are the texts as they arrive.

What happens in the recording:

1. A customer calls a plumbing company and nobody answers. The caller gets a text within seconds.
2. "Our water heater burst" goes to the on-call tech right away, while the intake keeps running.
3. The caller asks what it will cost. The workflow never gives a price and asks its question again.
4. Address and name come in, and the summary goes to the owner and to a webhook.
5. The same intake in Spanish.
6. A web lead without the consent box gets no AI call. With the box ticked, the call starts.
7. Twilio fails three times, and the on-call tech is told.

Every run is tested against a live n8n (14 checks), including a repeated webhook, STOP, a gas smell (leave the building, call 911) and price questions halfway through the intake.

Twilio and the voice agent are stand-ins in this recording. The company and the callers are made up. n8n ran locally in Docker, and the workflow file itself is not in this repository.

Built by Mike Dufour, [Haven Digital Ltd](https://havendigital.co.uk). Need something like this? mike@havendigital.co.uk
