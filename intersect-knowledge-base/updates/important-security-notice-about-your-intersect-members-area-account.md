# Important security notice about your Intersect Members Area account

On 6 and 7 December 2026, in which an unauthorised person accessed and copied personal data. Your account was among those held on the affected system, so we are contacting you as a precaution.

Below we explain what happened, what information was involved, what we are doing about it and what you can do to protect yourself.

## What happened

On 7 December 2026, we became aware that an unauthorised third party exploited a vulnerability in custom application programming interface (API) code in the backend system supporting the Intersect Members Area, which handles member accounts, memberships, payments, voting and committee rewards. The attack took place on 6 and 7 December 2026.

The attacker exploited this vulnerability to obtain an administrator’s password-reset token and take over the account; this gave the attacker access to the secrets stored in the backend, including the database credentials.&#x20;

We took the affected system offline at 07:04 (UK time) on 7 December 2026, which ended the attacker’s access to it. Because the attacker also obtained keys used by the system, we have replaced those keys as well. We have started a forensic investigation with independent specialists, supported by our technical service provider.

## What information was affected

Our investigation has identified that the attacker copied records containing the following types of information may be affected:

* Names, email addresses, telephone numbers, postal and billing addresses, and social media handles.
* Membership and account records.
* Login tokens, which are set up to autoexpire so no login token can be considered valid, also with the back end offline they can’t be used&#x20;
* Payment details (specifically wallet addresses and last 4 digits of payment cards and card type), member transaction records.&#x20;
* Copies of passports or driving licences or national ID provided by some members for the purpose of identity verification. No biometric data is involved.
* Tax identification numbers and related tax held to establish members' tax residency and for travel rule reporting.
* Voting records and voting answers. Intersect Governance voting records do not reveal political opinions or other special category data, but only members choices on internal matters
* The public wallet addresses of 21 committee members, committee reward claims and the committee rewards export.
* NFTs Mint records and reward-claim records.

The above confirms the types of data affected, but is dependent on the information you shared with us. For example, whether you have voted, received payments or claimed committee rewards.

## What information was not affected

* The Cardano blockchain and network. The incident was limited to Intersect's own Member Area and associated operational hot wallets (approximately 4,400 ada)
* Members' wallets and funds. Intersect never holds members' wallet recovery phrases or private keys, and the Member Area did not store passwords.
* Intersect's other systems and services, including our Treasury Reserve smart contract infrastructure, website, and Knowledge Base.

## What this means for you

Information of this kind could be used to send convincing phishing messages, to impersonate you or Intersect, to attempt identity theft or fraud, or to try to divert payments or rewards.

The attacker also obtained keys that could be used to send emails that appear to come from Intersect. We have replaced those keys, but please be particularly careful with any message that appears to come from Intersect or anyone acting on our behalf.&#x20;

What you can do to protect yourself

* Be cautious of unexpected emails, text messages, telephone calls, social media messages or login links, and do not provide personal or financial information in response to unsolicited requests.
* Be particularly wary of unexpected calendar invitations or meeting requests that appear to come from Intersect. The attacker has already used one to send phishing messages. Do not open links or attachments in them.
* Access Intersect services only by typing our official website address into your browser, rather than through links in messages.
* Intersect will never ask for your wallet recovery phrase or private keys, and you should never share them with anyone.
* Do not sign any blockchain transaction you did not expect.
* Monitor your bank and card accounts for unusual activity and contact your bank or card provider if you notice anything suspicious.

## What we are doing

We have taken the affected system offline and replaced all exposed passwords and keys. We have also cancelled all member login tokens and removed changes made by the attacker, and hardening of our backend continues. We are checking and correcting member, wallet and reward records where applicable.

We have reported this incident to the Information Commission's Office (ICO), the data protection authorities in all affected countries, and to the relevant law enforcement agencies.&#x20;

The affected Members Area services will remain unavailable until the necessary security and recovery measures have been completed and independently checked.

We have sent each member an email with full details of actions that can be taken to members, this will arrive from dataprotection@intersectmbo.org.

## Membership badges

The attacker removed the information that allows wallets and blockchain explorers to display membership badges, so your badge may not display correctly at present. The original information remains recorded on the blockchain, and we are working to restore it. The attacker also obtained a key that can create badges under our NFT policy; accordingly, we have stopped issuing NFTs under that policy and will issue future badges under a new one. We no longer recognise any NFT created under the old policy on or after 6 December 2026.&#x20;

Because the attacker controls the records that wallets read NFT details from, any name, image or link your wallet shows for a CIP-68 NFT may come from the attacker. Do not click links or open files shown in your wallet or on blockchain explorers for these badges. Older badges in the CIP-25 format are not affected.

## Further information and support

We will send you a further update by 17th December 2026 and will contact you directly if you need to take further steps. Updates will also be published on our website: intersectmbo.org

If you have questions, or receive a message you think may be suspicious, please contact our dedicated support team at support@intersectmbo.org . You can also contact our data protection contact via [dataprotection@intersectmbo.org](mailto:dataprotection@intersectmbo.org).

We are sorry for this incident and the concern it may cause. We recognise our responsibility to protect the information you have entrusted to us, and we will keep you informed as our investigation continues.

<br>
