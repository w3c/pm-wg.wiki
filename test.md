W3C

# Verifiable Credentials Working Group Telco	03 May 2023

Attendees
Present
andres, awhitehead, brent, dlongley, dmitriz, dwaite, gabe, gnatran, hsano, ivan, jandrieu, kristina, mccown, mirceanistor, oliver, orie, pauld, PDL_ASU, Przemek, selfissued, shigeya, tallted, will

Regrets

Contents
- [Work Item status updates/PRs](https://www.w3.org/2023/05/03-vcwg-minutes.html#t01)
- [Proposal](https://www.w3.org/2023/05/03-vcwg-minutes.html#t02)
- [Work Item status updates/PRs](https://www.w3.org/2023/05/03-vcwg-minutes.html#t03)
- [w3c/vc-di-bbs#86](https://www.w3.org/2023/05/03-vcwg-minutes.html#t04)
- [w3c/vc-json-schema](https://www.w3.org/2023/05/03-vcwg-minutes.html#t05)
- [w3c/vc-status-list-2021](https://www.w3.org/2023/05/03-vcwg-minutes.html#t06)
- [w3c/vc-di-eddsa](https://www.w3.org/2023/05/03-vcwg-minutes.html#t07)
- [w3c/vc-di-ecdsa](https://www.w3.org/2023/05/03-vcwg-minutes.html#t08)
- [w3c/vc-data-integrity](https://www.w3.org/2023/05/03-vcwg-minutes.html#t09)
- [w3c/vc-jwt#77](https://www.w3.org/2023/05/03-vcwg-minutes.html#t10)
- [https://github.com/w3c/vc-data-model/pulls?q=is%3Apr+is%3Aopen+sort%3Aupdated-asc](https://www.w3.org/2023/05/03-vcwg-minutes.html#t11)
- [w3c/vc-data-model#1035](https://www.w3.org/2023/05/03-vcwg-minutes.html#t12)
- [w3c/vc-data-model#1023](https://www.w3.org/2023/05/03-vcwg-minutes.html#t13)
- [w3c/vc-data-model#1083](https://www.w3.org/2023/05/03-vcwg-minutes.html#t14)
- [w3c/vc-data-model#1066](https://www.w3.org/2023/05/03-vcwg-minutes.html#t15)
- [Summary of resolutions](https://www.w3.org/2023/05/03-vcwg-minutes.html#ResolutionSummary)


brent: agenda for today
… agenda review
… PR primarily in VCDM + work item status updates and with whatever time is remaining we will discuss issues
… we also had one proposal for FPWD
… any other topics folks have for today?
… intros?

Work Item status updates/PRs
brent: work item status updates and PRs
… we will move into proposal first

Proposal
brent: Orie, do you have text for proposal?

orie: i do not, we should construct
… but can do intro
… we have adopted work item called VC Data Integrity BBS
… will share link

<Orie> [w3c/vc-di-bbs](https://github.com/w3c/vc-di-bbs)

orie: had several rounds of cleanup since adopted
… and issue grooming
… good discussions in key areas where we want to do work and risks
… tobias and orie both believe it is important that this is worked on
… ask for FPWD
… to start clock and continue work that is already happening

brent: i'm constructing text for proposal but need get formal name of spec
… is there an FPWD version yet?

orie: is the expectations to prepare a FPWD before asking group?

ivan: no rule for that

ivan: process is acceptable

ivan: should work

<brent> Proposal: Publish the Securing VCs with BBS specification as a First Public Working Draft with a short name of vc-di-bbs with a target publication date of May 18th 2023

<brent> +1

<Orie> +1

brent: not anybody jumping on queue

<dlongley> +1

+1

<ivan> +1

<shigeya> +1

<will> +1

<PDL_ASU> +1

<JoeAndrieu> +1

<decentralgabe> +1

<awhitehead> +1

<hsano> +1

<greg_natran> +1

<dmitriz> +1

brent: no objections

<andres> +1

RESOLUTION: Publish the Securing VCs with BBS specification as a First Public Working Draft with a short name of vc-di-bbs with a target publication date of May 18th 2023

brent: hearing no objections, resolved
… next steps, orie will work with ivan to get it out

<Orie> Thank you, I will prepare the PR

ivan: was referring to editor's draft. want to have it done before the AC meeting
… can wait until tomorrow. it should be on issue list by friday.
… you will run by usual checkers?

orie: yes

Work Item status updates/PRs
brent: brief status update on each work items
… most attention today on backlog of PRs in VCDM
… just had an FPWD on bbs.
… anything else on bbs?

orie: open PR that has a full pass on. covers substantial amount of updates
… is it ok to merge the PR before running through doc checker?

[w3c/vc-di-bbs#86](https://github.com/w3c/vc-di-bbs/pull/86)
orie: i want to direct attention to PR. a lot of stale content in the PR.
… should be advantageous to merge it

orie: if merge PR then can easily issues that FPWD might surface

ivan: if you cannot finish doc by today then tomorrow we cannot run whole thing and this might be problem because next week there won't be a meeting. that might put the publishing date at risk
… unfortunate because AC meeting next week

orie: PR addresses several issues. fixes linking scenarios. tha tis the part to ask for permissions to merg.

<dlongley> +1 to merge this PR

brent: would accelerate ability to create FPWD draft?

orie: correct

brent: as long as sign off by co-editor, then go for it. since FPWD we are very early on anyways.

<PDL_ASU> no objections here.

brent: any objections to that course of actions?

orie: i doubt tobias (co-editor) can review this on time

brent: no objections noted
… tobias' approval does not have to be super formal as long as it exists

orie: if objections then i will revert it
… but unlikely there will be any

brent: comfortable with that approach
… json schema updates?

<decentralgabe> [w3c/vc-json-schema#132](https://github.com/w3c/vc-json-schema/pull/132)

[w3c/vc-json-schema](https://github.com/w3c/vc-json-schema)
gabe: we have a PR up, the draft before FPWD

<Zakim> decentralgabe, you wanted to discuss json schema status update

gabe: incorporate a number of issues that were outstanding but it would be good to have another look

brent: any comments on json schema?

[w3c/vc-status-list-2021](https://github.com/w3c/vc-status-list-2021)
brent: looking at status list 2021
… can anybody talk to this work item?

orie: several open PRs
… for some no reason why we cannot merge it
… eg PR 46
… requires some changes but not clear what folks are requesting to change

<brent> [w3c/vc-status-list-2021#46](https://github.com/w3c/vc-status-list-2021/pull/46)

<Orie> [w3c/vc-status-list-2021#46](https://github.com/w3c/vc-status-list-2021/pull/46)

orie: then PR 60

<Orie> [w3c/vc-status-list-2021#60](https://github.com/w3c/vc-status-list-2021/pull/60)

orie: adding JSON Web Tokens to the spec

<Orie> [w3c/vc-status-list-2021#61](https://github.com/w3c/vc-status-list-2021/pull/61)

<Orie> [w3c/vc-status-list-2021#62](https://github.com/w3c/vc-status-list-2021/pull/62)

<Orie> [w3c/vc-status-list-2021#63](https://github.com/w3c/vc-status-list-2021/pull/63)

orie: closing tags
… it would be good to have some discussions of PRs with changes requested

brent: we want to have PRs merged out of call time
… if folks who need to review are not responding, pls reach out but in general avoid the need for call time to merge PRs
… if consensus cannot be found in the comments of 46 then we can have call time but ideally we won't need it

[w3c/vc-di-eddsa](https://github.com/w3c/vc-di-eddsa)
brent: next work item is data integrity eddsa
… anyone can update on this work item?
… dmitri?

dmitri: no updates at the moment
… ongoing work, will keep folks posted

brent: moving to

[w3c/vc-di-ecdsa](https://github.com/w3c/vc-di-ecdsa)
brent: ecdsa for data integrity
… in absence of editors we skip
… and let's go to data integrity now

[w3c/vc-data-integrity](https://github.com/w3c/vc-data-integrity)
brent: any updates?

<selfissued> In https://github.com/w3c/vc-status-list-2021/pull/46, I'm asking for the spec to use the HTTP 404 (Not Found) error code. Is there a reason that isn't reasonable?

dave: PRs coming along nicely, a couple of deprecation things for vocab which are approved. so those might be getting merged if no objections
… work continues on other issues
… any questions on data integrity?

[w3c/vc-jwt#77](https://github.com/w3c/vc-jwt/pull/77)
brent: moving to vc jwt spec

orie: can cover it
… mike p has made a pass on vc jwt and there is a lot of content he is updating
… large PR but very much needed
… spec feels light and a lot of paragraphs build out the feeling of the spec
… personally don't like those sections but acknowledges that other readers prefer that
… a few unresolved suggestions but my feedback is non-blocking
… kristina has requested changes but not sure if mike addressed them?

brent: kristina will re-revieww
… anything else that is vc jwt related that editors want to cover?
… next up is core spec

https://github.com/w3c/vc-data-model/pulls?q=is%3Apr+is%3Aopen+sort%3Aupdated-asc
brent: PRs
… for some of these we are at the point whether consensus is possible
… if not possible, then suggesting closing PRs
… first PR we are going to look at today
… PR 1035

[w3c/vc-data-model#1035](https://github.com/w3c/vc-data-model/pull/1035)
brent: rendering property
… a few approvals, a copule of folks requesting changes
… my read is that this will be addressed by rendering property being added to the table of reserved properties
… so anticipate being resolved by that
… so, i don't assume we need conversation on that

<Orie> There is also a new CCG work item proposal for the rendering property [w3c-ccg/community#244](https://github.com/w3c-ccg/community/issues/244)

brent: if no conversation, we can move on

[w3c/vc-data-model#1023](https://github.com/w3c/vc-data-model/pull/1023)
brent: nobody wanted to speak to that
… next up is PR 1023

brent: gabe, what needs to be done to move this forward?

<kristina> PR 1035 should be closed when rendering gets added to the reserved table

gabe: some discussion whether there should be a single credential schema possible per credential
… or something else
… i want to have one defined in the VCDM
… but need to discuss what people think

dave: we already have mechanism for starting a set
… for the case where we have more than one thing in the data model
… if we are saying if we want to support either way, ability to have multiple schemas in a VC, i would expect to use that mechanism

<Orie> The current JSON-LD context does not define credentialSchema as a container... https://github.com/w3c/vc-data-model/blob/main/contexts/credentials/v2#L18

dave: if not, if different credential schema types can become multitype schemas then i would expect that somebody creates a multi purpose mechanism
… i don't know if we need to invent a new thing to do that

<Zakim> decentralgabe, you wanted to speak about complexity of multiple schemas

dave: not sure about the arguments and what are tradeoffs?

gabe: not exactly an accurate representation
… arguing for keeping complexitiy in specific type specifications
… that is the purpose of having types for defining processing logic
… want to avoid complextiy in data model

orie: agree with gabe
… dave is aruging that json-ld expansion can handle all of that
… how to deal with polymorphism
… let's not do any json-ld processing

<decentralgabe> correct @brent

brent: if i understand correctly if multiple schemas are present and the processing rules that then apply that we limit schemas to a single schema differentiated by types, so processing rules for single schema can be defined by the type and we also reconigze that multiple schemas can be developed by having a composed schema
… fair summary?
… is this something we can come to some agreement?

<Zakim> dlongley, you wanted to say use of one or more schemas is up to the verifier, not the VC data model spec

dave: i don't know where i am at on this issue in particular
… json-ld is sort of red herring

<Orie> We are basically saying what is legal value for `credentialSchema`... object, array string or all of them.

dave: json-ld processors will find out a way to handle that no matter what we put into the spec

<Orie> +1 dlongley

dave: whether or not schemas are used is up to verifier

<Orie> Sounds like we don't need to say anything if the verifier just knows how to do JSON-LD processing.

dave: we can keep the data model simple and we can still put specific rules in specific type spec
… and then up to verifier if follows rule or not

oliver: I am in favor of keeping complexity on the `type` side.

dmitri: initial thought
… multiple items in cred schema was initially confusing. but then realized that
… easy to understand example is different schema languages where multiple schemas would make sense

<dlongley> +1 to dmitriz, multiple schema languages

<decentralgabe> dmitri, that can easily be handled *within* a type

dmitri: shacl schema or json schema or whatever schema language other come up with

<dlongley> decentralgabe: a new "multi" type will just need to be invented

sure, so we say `credentialSchema` supports array, object or string... and let `type` handle multiple langauges?

dmitri: question is if we need to specify and or or semantic for that field

and the core data model does not comment on the complexity?

<decentralgabe> yes, multi type > complex rules in the data model

brent: encourage folks to have that conversation

<dmitriz> @Orie - that seems reasonable

<dlongley> data model doesn't need those rules regardless

brent: we would like to have this PR to move forward
… moving to next PR
… presentation schema

seems like we are really just saying "the core data model is JSON-LD" with extra words.

brent: will probably also addressed by table of reserved properties, so we skip it

[w3c/vc-data-model#1083](https://github.com/w3c/vc-data-model/pull/1083)
<dmitriz> @decentralgabe - re "multiple schemas can be handled within a type" -- yeah, that's true too

brent: next up is PR 1083

orie: default vocab expansion in v2 context. it is there to make v2 context usage easier. this PR is about vocab expansion.
… we are trying to give good guidance
… cleaning up PR

brent: feels like this PR is making progress. what are next steps?

orie: additional reviews would be helpful
… want to remove JS from page
… to prevent xss
… no json-ld IRIs on the page

[w3c/vc-data-model#1066](https://github.com/w3c/vc-data-model/pull/1066)
brent: next up is PR 1066
… request for changes from manu but not here

orie: goals
… technical recommendation contains malformed JSON-LD
… PR intends to remove 404
… manu and dave and potentially others have a model of what example they'd like to see examples in the core spec
… examples that contain multiple contexts
… but i don't like examples with multiple contexts
… just having some conversation on different opinions on examples

<Zakim> dlongley, you wanted to say something different

dave: just quick clarification
… we should have examples of both
… first examples should be issuer independent vocabs

I am also in favor of examples of both, as I stated.

dave: and then issuer dependent vocabs but we should also say that this could be a risk

Not sure I agree regarding the "market failures" statement

but i look forward to reviewing text that elaborates on that.

dave: we should fix context instead of deleting them from examples

brent: two paths possible
… one PR gets merged and then issue gets created

There are already open issues that track handling examples.

brent: agree that the links in the examples should work
… the other option is to create another PR that fixes the broken links

dave:
… another PR somewhere
… to define an examples v2 context
… that has examples vocab in it
… not looked into it recently
… but if gets traction
… then we can merge that
… because fixes broken links
… and then can iterate on context

[w3c/vc-data-model#1111](https://github.com/w3c/vc-data-model/pull/1111)

dave: to improve examples

^ that is the PR he is refering too

brent: orie?

orie: haven't had a chance to review it

<dlongley> i think it's this one actually? ... double checking... [w3c/vc-data-model#1110](https://github.com/w3c/vc-data-model/pull/1110)

brent: other PRs will be possibly addressed by reserved properties table
… currently two PRs, 1097 and 1108

<dlongley> yeah, it's PR 1110 that i was mentioning.

brent: attempting to add properties to table
… encouring to review those PRs

ivan: in calendar invite i changed already to use new zoom url. please don't put URL in public channel.
… refresh calendars if you are subscribing to W3C calendars
… new URL is there

brent: please refresh invites to get the new zoom URL

Summary of resolutions
[Publish the Securing VCs with BBS specification as a First Public Working Draft with a short name of vc-di-bbs with a target publication date of May 18th 2023](https://www.w3.org/2023/05/03-vcwg-minutes.html#r01)

