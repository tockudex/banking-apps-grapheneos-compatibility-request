Request for GrapheneOS compatibility in [Banking app] strong customer authentication

Dear [Bank name] team,

I am a customer of [Bank name], and I am writing to ask that you make the [Banking app] compatible with GrapheneOS, a privacy-focused, open-source Android operating system.

Although GrapheneOS is designed to strengthen Android's security model and is generally regarded as offering stronger privacy and security protections than standard Android, is not officially supported nor endorsed by Google.
Therefore, the Google Play Play Integrity API that [Banking app] relies on are not available on devices running GrapheneOS.
As a result, I and many other of your customers currently have to use a separate smartphone just to confirm login and payment requests for strong authentication.
This is inconvenient, and it means a second device is needed for an action my phone could handle securely on its own.

Play Integrity also has a weakness that a security-focused bank should weigh.
Its default verdict does not check how recent a device's security updates are.
Only the optional strong level requires a security update from the last year, and developers must opt in to it.
A device that has stopped receiving updates can therefore still pass by default, while a current, hardened system such as GrapheneOS is refused.
Hardware-backed key attestation can check the operating system's patch level directly, so the bank could verify what actually matters for security without relying on Google's judgement of the device.

On the other hand, Hardware-backed key attestation lets an app verify that a key was generated in secure hardware on a genuine device running a properly signed operating system, without depending on Google services.
This attestation is part of the Android Open Source Project and as such is available on every recent Android smartphone.
Supporting it in addition to Play Integrity would let [Banking app] confirm device integrity while allowing customers on other Android systems to use the app without constraints.

Supporting it would not weaken your banking app's security, quite the opposite.
It would give security-conscious customers a way to use your service on a device they trust, while ensuring highest security standards.
GrapheneOS has published a guide for developers to properly implement attestation compatibility at https://grapheneos.org/articles/attestation-compatibility-guide, which I hope your team will review.

Kind regards,

[Your name]
