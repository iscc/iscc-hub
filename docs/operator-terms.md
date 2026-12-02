---
icon: lucide/scale
description: The terms every hub in the hub list accepts, the hub of the ISCC Foundation included
---

<!--
Legal text of the ISCC Foundation. Do not edit, reword or restyle it, not even to match the style of the other pages.
It changes only when the Foundation publishes a new version (section 7).
-->

# ISCC-HUB Operator Terms

Version 0.1 · Applies to testnet (realm 0) and mainnet (realm 1)

## Preamble

The ISCC Discovery Protocol is a shared infrastructure for identifying content across every medium and industry. It is
meant to be credibly neutral: the rules are short, public, stewarded by a non-profit foundation and the same for every
operator, the Foundation's own hub included. Every hub keeps an open, append-only log that anyone can read, mirror and
verify, so nobody has to rely on any single party's word. When publishers, rights organisations, libraries, research
institutions and AI developers each run their own hub, the network gets stronger. Records do not depend on any single
operator: they stay verifiable across organisations and borders even when a hub goes away, and declarants are free to
choose any hub. These terms are the minimum operators owe each other and the public.

## Terms

These terms apply to every hub listed in the HUB-LIST during the network launch phase, including the hub the ISCC
Foundation runs itself. "Foundation" means Stichting ISCC Foundation, a non-profit foundation under Dutch law, Hengelo,
the Netherlands (KvK 74793241). You accept them by submitting the pull request that adds your hub to `hubs/testnet.yaml`
or `hubs/mainnet.yaml`. They are deliberately short. On testnet (realm 0), the log retention and exit obligations in
section 2 and delisting for inactivity in section 5 do not apply, and the Foundation may reset the testnet at any time.
Once the network has grown (we expect around 10 to 20 independently operated mainnet hubs), they will be replaced by a
governance framework developed together with the operators.

### 1. What you get

- A listing in the HUB-LIST and a HUB-ID. Listing is free during the network launch phase. The Foundation expects to
    introduce fees for listing or network services after the launch phase and will announce them at least 3 months in
    advance.
- Equal treatment: the same terms, checks and decisions apply to every operator, including the Foundation's own hub.
- Network services: the Foundation operates a monitor (<https://monitor.iscc.io/>) that verifies and archives the log of
    every listed hub, and a global search index (<https://search.iscc.io/>) across all listed hubs. Both cover every hub
    equally and at no cost during the network launch phase. Monitoring results are published; the index is open to
    anyone.
- Written reasons for any refusal, suspension or delisting, and a chance to respond before a delisting.
- At least 30 days' notice of protocol changes that affect you, except urgent security fixes.

### 2. What you commit to

1. **Conformance.** Run software that conforms to the current version of the ISCC Discovery Protocol specifications
    published at <https://ieps.iscc.codes/>. One hub per HUB-ID; never two databases under the same HUB-ID. You are not
    in breach while the notice period for a protocol change is running.
2. **Public log.** Keep the complete transparency log public, free of charge, without login, and append-only. Anyone may
    read, copy, index and mirror it. You grant the Foundation and the public a free, perpetual and irrevocable licence
    to do so, and you make sure your declaration terms allow this. Never alter, reorder or remove a committed entry.
    Deletion requests are recorded as deletion entries; you may suppress a declaration from your own responses under
    your redaction policy; and you may prune stored record and tile data under a published retention policy, as the
    ISCC-Log specification allows, while keeping the checkpoints needed to verify what remains.
3. **Keys.** Keep the signing key safe. Report a suspected compromise to the Foundation within 72 hours.
4. **Your policies.** Publish a declaration policy (who may declare on your hub and under which conditions: open,
    permissioned, identity checks, fees - your choice) and a redaction policy with a contact for complaints. You decide
    and enforce them.
5. **Contacts.** Keep a technical and a security contact working, and answer the Foundation's requests about your
    listing.
6. **Law.** You are responsible for operating your hub lawfully in your jurisdiction, including data protection. The
    Foundation is not a party to your relationship with your declarants.
7. **Exit.** Give 30 days' notice before you stop. Keep the log public for 3 months after the hub stops operating. The
    Foundation's archive keeps a copy so existing ISCC-IDs stay resolvable. After an exit, the hub is shown as retired,
    its ISCC-IDs resolve through the archive, and its domain is no longer treated as authoritative.

### 3. Your domain and your title

Discovery results and ISCC-ID resolution show the domain of the hub that issued the ID. The domain is how the network
tells operators apart and how users know whom they are dealing with.

- Run your hub on a domain you control that identifies you or your brand, not on a generic or third-party domain.
    Domain, HUB-ID and realm stay fixed for the life of the hub.
- Don't use "ISCC" in the hub's domain, product or company name without the Foundation's written consent, and don't
    choose names that suggest official status or ownership of a territory or sector ("ISCC Switzerland", "ISCC Global
    Registry", "Official ISCC Hub", "the European ISCC registry"). Such names risk undermining the neutrality of the
    ISCC standard and hub network and eventually reduce its overall value proposition for any participant to join.
- Use the protocol's role names for what they are. An ISCC-HUB records declarations; an ISCC-REGISTRY holds metadata and
    an ISCC-GATEWAY routes to registries. Don't call your hub a registry. If you operate a registry on top of your hub,
    name it after your own brand ("[Brand] Registry"); "ISCC Registry" and similar names are not available to any
    operator.
- While your hub is listed on mainnet, you may call yourself an ISCC Network Operator and use the designation together
    with your HUB-ID ("ISCC Network Operator · HUB-ID 0003"). You may also say that your hub is "an ISCC-HUB" or "listed
    in the ISCC HUB-LIST". The Foundation publishes badge files and usage rules.
- Testnet hubs may say they run "an ISCC-HUB on testnet" but don't carry the designation.

### 4. One network, no exclusivity

- A listing grants no exclusive or preferential rights of any kind: not by territory, sector, language or customer
    group. The Foundation may list any number of other hubs, anywhere. Declarants may use any hub.
- HUB-IDs are allocated when a hub goes live, one per independent log. They cannot be reserved, sold or transferred
    separately from the hub. Operators under common control count as one operator, and the Foundation may decline
    further HUB-IDs where there is no operational need.
- The HUB-LIST is the list the Foundation publishes in this repository. Copies, forks and other lists are not the
    HUB-LIST, and inclusion in them must not be presented as a listing. The IDP specifications and the HUB-LIST are
    maintained by the Foundation. A listing grants no right to use the names ISCC, ISCC-HUB, ISCC-ID or HUB-LIST beyond
    section 3, and the Apache 2.0 licence of the software grants no rights to them.
- Operators may form groups with their own admission rules and services. Such a group does not bind other hubs, is not a
    listing criterion, and cannot restrict access to any public log.
- A listing gives no governance rights. The Foundation decides on listings, HUB-IDs, specifications and these terms,
    applies them equally, and will develop the future governance framework with all operators. No operator or group of
    operators acquires control over the HUB-LIST. Technical changes go through the public IEP process at
    <https://ieps.iscc.codes/>, where operators can propose and comment. The Foundation will convene a technical steering
    group of operators once ten independently operated mainnet hubs are listed.

### 5. Suspension and delisting

The Foundation may mark a hub inactive immediately if its log was altered or rewritten or served differently to
different observers, if its signing key is compromised and not replaced, or if the law requires it. It may delist a hub
after 30 days' notice if the log or the hub has been unreachable for more than 30 days, the contacts don't respond, the
hub has issued nothing 12 months after allocation, or a material breach is not remedied. A HUB-ID that has issued
ISCC-IDs on mainnet is never reassigned; the ISCC-IDs it issued remain valid records.

### 6. What the Foundation does and doesn't do

The Foundation maintains the HUB-LIST, the specifications and the reference implementation, operates the monitor, the
archive and the global search index for all listed hubs, and may run its own hubs. It provides these services with
reasonable care but does not guarantee their availability. It does not verify, endorse or certify operators, declarants
or declarations; a listing means only that the operator has accepted these terms and the hub passed the listing checks.
Software and the HUB-LIST are provided as is, without warranty. The Foundation is liable only for intent and gross
negligence, and you hold it harmless against claims arising from the operation of your hub. The archive and the global
search index honour deletion entries and published redactions of the issuing hub; after a hub has stopped, redaction
requests go to the Foundation.

### 7. Changes

The Foundation publishes new versions of these terms in this repository with a summary of changes. The summary states
whether a change is material; other changes take effect on publication. Material changes take effect 30 days after
publication; an operator who does not accept them may withdraw its hub. The Foundation may transfer the HUB-LIST and its
rights and obligations under these terms to a non-profit successor organisation; you consent to this in advance. Dutch
law applies.

### Acceptance

The listing takes effect when the Foundation merges the pull request. Add this line to the description of your listing
pull request:

> [Legal name of operator], [country of registration], accepts the ISCC-HUB Operator Terms v0.1 for the hub at [URL],
> HUB-ID [n], realm [testnet/mainnet]. Contact: [email]. Submitted by [name, role], who is authorised to act for the
> operator.
