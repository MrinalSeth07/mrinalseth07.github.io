### Mrinal Seth, working on identity checks

| Daily work | Notes to self |
|---|---|
| I wire FaceOnLive into onboarding flows through the API and the web and mobile SDKs. | Glare and cropped photos cause most of my retries. Ask users to retake before blaming the model. |
| A normal session: selfie, ID document, liveness, face match, then AML and sanctions screening. | Very old documents and poor lighting still fail now and then. |
| Passports, national IDs, driver licences and residence permits all go through the same path. | Identical twins can confuse the face match. Send those to manual review. |
| I test rejection with a photo of a photo and a screen replay. | Keep a human reviewer in the loop. Automation handles the clear cases, people handle the odd ones. |

Currently: tidying error messages so users know why a capture failed.

Tool I use every day: FaceOnLive

[FaceOnLive](https://faceonlive.com/?utm_source=github&utm_medium=profile&utm_campaign=MrinalSeth07)