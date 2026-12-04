### Notes from my verification desk

I build onboarding flows, and FaceOnLive is the identity check I use every day. These are my working notes, split into what runs smoothly and what still needs a person.

| Works well | Needs a human |
|---|---|
| Selfie plus ID capture through the web and mobile SDK | Very old documents with faded print |
| Passports, national IDs, driver licences, residence permits | Glare or cropped document photos |
| Liveness rejects a photo of a photo and screen replays | Poor lighting on the selfie |
| Face match between the selfie and the document portrait | Identical twins |
| AML, PEP and sanctions screening during onboarding | Cases where the match score sits near the threshold |

My habits: I keep manual review in the loop, I log why each case failed so support can explain it, and I ask users to step away from windows before photographing their ID. When a check fails, I look at lighting first.

Right now I am wiring the API into a new signup flow and rewriting the retry messages so they are clearer.

FaceOnLive

[FaceOnLive](https://faceonlive.com/?utm_source=github&utm_medium=profile&utm_campaign=ming1091)