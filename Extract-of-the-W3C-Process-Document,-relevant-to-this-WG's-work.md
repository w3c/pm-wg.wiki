
### [§ 6.2.3. Classes of Changes](https://www.w3.org/2023/Process-20230612/#revised-rec-features)

This document distinguishes the following 5 classes of changes to a document. The first two classes of change are considered **editorial changes**, the next two **substantive changes**, and the last one registry changes [not reproduced here].

1. [**No changes to text content**](https://www.w3.org/2023/Process-20230612/#class-1)

    These changes include fixing broken links, style sheets, or invalid markup.

2. [**Changes that do not functionally affect interpretation of the document**](https://www.w3.org/2023/Process-20230612/#class-2)

    For Recommendation-track technical reports specifically, this constitutes changes that do not affect conformance, i.e. changes that reasonable implementers would not interpret as changing architectural or interoperability requirements or their implementation. Changes which resolve ambiguities in the specification are considered to change (by clarification) the implementation requirements do not fall into this class.

    Examples of changes in this class include correcting non-normative examples which clearly conflict with normative requirements, clarifying informative use cases or other non-normative text, fixing typos or grammatical errors where the change does not change requirements.

    If there is any doubt or disagreement as to whether a change functionally affects interpretation, that change does not fall into this class.

3. [**Other changes that do not add new features**](https://www.w3.org/2023/Process-20230612/#class-3)

    For Recommendation-track documents, these changes may affect conformance to the specification. A change that affects conformance is one that:

    - makes conforming data, processors, or other conforming agents become non-conforming according to the new version, or
    - makes non-conforming data, processors, or other agents become conforming, or
    - clears up an ambiguity or under-specified part of the specification in such a way that data, a processor, or an agent whose conformance was once unclear becomes clearly either conforming or non-conforming.

4. [**New features**](https://www.w3.org/2023/Process-20230612/#class-4)

    Changes that add new functionality, such as new elements, new APIs, new rules, etc.


>> Note: In the case of the PM WG, class 4 changes are allowed for Audiobooks and the Publication Manifest Recommendations, but are _not_ allowed for the EPUB 3.3 Recommendations

[…]

### [§ 6.2.4. Errata Management](https://www.w3.org/2023/Process-20230612/#errata)

Tracking errors is an important part of a Working Group's ongoing care of a technical report; for this reason, the scope of a Working Group charter generally allows time for work after publication of a Recommendation. In this Process Document, the term “erratum” (plural “errata”) refers to any error that can be resolved by one or more changes in classes 1-3 of section § 6.2.3 Classes of Changes.

[…]


---

[…]

### [§ 6.3.11. Revising a W3C Recommendation](https://www.w3.org/2023/Process-20230612/#revising-rec)

[…]

#### [§ 6.3.11.1. Revising a Recommendation: Markup Changes](https://www.w3.org/2023/Process-20230612/#revised-rec-markup)

A Working group _may_ request republication of a Recommendation to make corrections that do not result in any changes to the text of the specification. (See class 1 changes.)

[…]

#### [§ 6.3.11.2. Revising a Recommendation: Editorial Changes](https://www.w3.org/2023/Process-20230612/#revised-rec-editorial)

Editorial changes to a Recommendation require no technical review of the intended changes. A Working Group, provided there are no votes against the decision to publish, may request publication of a Recommendation to make this class of change without passing through earlier maturity stages. (See class 2 changes.)

[…]

#### [§ 6.3.11.3. Revising a Recommendation: Substantive Changes](https://www.w3.org/2023/Process-20230612/#revised-rec-substantive)

A [candidate correction](https://www.w3.org/2023/Process-20230612/#candidate-correction) can be made normative and be folded into the main text of the Recommendation, once it has satisfied all the same criteria as the rest of the Recommendation, including review by the community to ensure the technical and editorial soundness of the [candidate amendments](https://www.w3.org/2023/Process-20230612/#candidate-amendment). To validate this, the Working Group must request a [Last Call for Review of Proposed Amendments](https://www.w3.org/2023/Process-20230612/#last-call-review), followed by an [update request](https://www.w3.org/2023/Process-20230612/#update-requests). See [§ 6.3.11.5 Incorporating Candidate Amendments](https://www.w3.org/2023/Process-20230612/#change-review).

Alternatively, a Working Group may incorporate the changes and publish as a Working Draft—or, if the relevant criteria are fulfilled, publish as a Candidate Recommendation—and advance the specification from that state. (See class 3 changes.)

[…]

#### [§ 6.3.11.4. Revising a Recommendation: New Features](https://www.w3.org/2023/Process-20230612/#revised-rec-features)

New features (see class 4 changes) may be incorporated into a Recommendation explicitly identified as allowing new features using [candidate additions](https://www.w3.org/2023/Process-20230612/#candidate-addition). A [candidate addition](https://www.w3.org/2023/Process-20230612/#candidate-addition) can be made normative and be folded into the main text of the Recommendation using the same process as for [candidate amendments](https://www.w3.org/2023/Process-20230612/#candidate-amendment), as detailed in § 6.3.11.3 Revising a Recommendation: Substantive Changes.

[…]

---

Transition steps:

- Publishing an existing Recommendation with editorial changes: see https://www.w3.org/Guide/transitions2015?profile=REC&rec=editorial
- Publishing a Recommendation with candidate corrections (substantive changes): https://www.w3.org/Guide/transitions2015?profile=REC&rec=candidate-corrections
- Publishing a Recommendation with proposed additions (new features): https://www.w3.org/Guide/transitions2015?profile=REC&rec=proposed-additions