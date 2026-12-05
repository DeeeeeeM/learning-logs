from pathlib import Path

content = """# Social Engineering — Study Notes

## 1. Core Concepts

| Concept | Meaning |
|---|---|
| Social engineering | Manipulating people into revealing information or performing actions that compromise security. |
| Elicitation | Gaining knowledge or information from people through conversation and questioning. |
| Body language analysis | Observing facial expressions, head and eye direction, hand and foot movements, voice changes, word choice, and pauses. |
| Pharming | Redirecting a user to a fraudulent destination, often without the user realizing it. |

Elicitation may involve open-ended questions to learn about a person's viewpoints, values, and goals. Body language can provide context, but it does not reliably prove that someone is lying.

## 2. Types of Social Engineering Attacks

| Attack | Description |
|---|---|
| **Phishing** | Uses deceptive emails, links, or attachments to trick users into revealing credentials or other confidential information. |
| **Spear phishing** | A targeted phishing attempt tailored to a specific person, group, or organization using researched details. |
| **Whaling** | Targets executives or other high-profile individuals with access to valuable information or accounts. |
| **Vishing** | Voice phishing conducted through phone calls or other voice conversations. |
| **Smishing (SMS phishing)** | Uses text messages containing deceptive requests, malicious links, or malware delivery attempts. |
| **USB drop attack** | Leaves USB drives in places where someone may find and connect them, potentially exposing the system to malware. |
| **Watering hole attack** | Compromises a website that the intended victims commonly visit to target them when they return. |
| **Tailgating** | An unauthorized person enters a restricted area by following an authorized person, generally without their consent. |
| **Piggybacking** | An unauthorized person gains entry with the authorized person's consent. |
| **Dumpster diving** | Searches discarded materials for sensitive information. |
| **Shoulder surfing** | Observes someone's screen or keyboard to obtain passwords, personal information, or other confidential data. |
| **Badge cloning** | Copies an access card or badge to attempt unauthorized physical entry. |

### Important Distinctions

- **Phishing vs. pharming:** Phishing tricks users into interacting with a deceptive message or link. Pharming redirects users to a fraudulent destination.
- **Spear phishing vs. whaling:** Spear phishing targets specific individuals or groups; whaling specifically targets high-profile individuals, such as executives.
- **Tailgating vs. piggybacking:** Tailgating generally occurs without consent; piggybacking occurs with consent.
- **Watering hole:** Instead of directly targeting a victim with an email, the attacker targets a website the victim trusts or frequently visits.

## 3. Social Engineering Tools

### Social-Engineer Toolkit (SET)

Repository: https://github.com/trustedsec/social-engineer-toolkit

SET is a penetration-testing framework that includes social-engineering testing capabilities.

Launch it in a suitable lab environment:

```bash
setoolkit
```

The course material describes these capabilities:

- Spear-phishing attack vectors
- File-format payload demonstrations
- Email-template creation and delivery
- Listener configuration for testing payload callbacks

**Safety note:** The course example demonstrates how a crafted PDF payload and an email can be used to attempt to compromise a Windows system. Test these techniques only in an isolated lab with explicit authorization. Do not send malicious attachments, spoof real senders, or establish reverse shells against unsuspecting users or systems.

### Browser Exploitation Framework (BeEF)

- Official website: https://beefproject.com/
- GitHub repository: https://github.com/beefproject/beef

BeEF is a browser-security testing framework used to study browser exposure and the impact of cross-site scripting (XSS) vulnerabilities.

**XSS (cross-site scripting):** A vulnerability that can allow attacker-controlled scripts to run in a user's browser in the context of a vulnerable website.

### Call Spoofing Tools

| Tool | Description from the source material |
|---|---|
| SpoofApp | Mobile app described as allowing caller ID spoofing. |
| SpoofCard | Described as supporting caller ID changes, voice effects, call recording, background noises, and voicemail routing. |
| Asterisk | A legitimate VoIP management platform that can also be configured to present caller ID information. |

Caller ID can be manipulated, so it should not be treated as proof of a caller's identity.

## 4. Social Engineering Defense Checklist

- [ ] Verify unexpected requests for passwords, MFA codes, or sensitive information.
- [ ] Confirm unusual payment or account requests through a separate, trusted channel.
- [ ] Inspect links and attachments before opening them.
- [ ] Be cautious of urgent messages claiming to come from executives or IT support.
- [ ] Never connect an unknown USB drive to a work or personal computer.
- [ ] Prevent tailgating with visitor controls and secure entry procedures.
- [ ] Shield keyboards and screens from nearby observers.
- [ ] Destroy sensitive documents and storage media securely before disposal.
- [ ] Report suspicious calls, messages, emails, and physical access attempts.
- [ ] Use authorized security-awareness simulations to measure and improve employee awareness.

## 5. Quick Review

| Question | Answer |
|---|---|
| What is elicitation? | Gaining information from people through conversation or questioning. |
| Which attack targets executives? | Whaling. |
| Which attack uses phone calls? | Vishing. |
| Which attack uses SMS? | Smishing. |
| Which attack uses a compromised website frequented by victims? | Watering hole attack. |
| Which attack involves leaving USB drives for people to find? | USB drop attack. |
| What is shoulder surfing? | Watching someone enter or view sensitive information. |
| What is the difference between tailgating and piggybacking? | Tailgating generally occurs without consent; piggybacking occurs with consent. |
| What does SET stand for? | Social-Engineer Toolkit. |
| What does BeEF help assess? | Browser security and risks associated with issues such as XSS. |
