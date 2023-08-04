This is, hopefully, a good summary of the various publication steps we have to follow for our Recommendation revisions.

General background: every time a new publication is made, _it is a Recommendation, not a Working Draft_. In other words, the document ***supersedes*** any earlier version of the Rec (IOW, the official URL will point to the revised version). This may explain why the publication requirements are somewhat convoluted 

In all cases, the publication itself has to go through the staff contact installing the document on `/TR`, and the webmaster doing his/her own magic. In other words, we have no echidna at our disposal at this stage.

### [Class 1](https://www.w3.org/2023/Process-20230612/#class-1) & [Class 2](https://www.w3.org/2023/Process-20230612/#class-2) changes

The WG has the right to publish such updates on its own decision, see formal [transition steps](https://www.w3.org/Guide/transitions2015?profile=REC&rec=editorial). Editorially, the document is published in its final version.
  
### [Class 3](https://www.w3.org/2023/Process-20230612/#class-3) changes

The WG has the right to publish such updates on its own decision, but a set of formal steps should be followed. 

- **[Candidate Corrections](https://www.w3.org/2023/Process-20230612/#candidate-correction)**: These play, roughly, the role of subsequent Candidate Recommendations Drafts, insofar as the WG can decide to publish without any further ado. See the formal [transition steps](https://www.w3.org/Guide/transitions2015?profile=REC&rec=candidate-corrections). *Editorially, the document is published with the changes clearly marked via `<del>` and `<ins>` elements (or equivalents).* Note that this step is _optional_, i.e., the group may decide to go for a Proposed Correction (see next point) right away.

- **Proposed Corrections** (a.k.a. ["Last Call for Review of Proposed Amendments"](https://www.w3.org/2023/Process-20230612/#change-review)): These play, roughly, the role of Proposed Recommendations, insofar as the AC is requested to review and vote on the proposed changes. See the formal [transition steps](https://www.w3.org/Guide/transitions2015?profile=REC&rec=proposed-corrections). *Editorially, the document is published with the changes clearly marked via `<del>` and `<ins>` elements (or equivalents), and the publication is accompanied by a call for an AC vote using the "usual" voting form.*

    Note that the review period must be at least 60 days. Note also that implementation testing results should be provided for the changed features, if applicable, just as for Candidate Recommendations.
 
- **Incorporating Changes into a Recommendation**: As its name suggests, all the changes are incorporated, i.e., the `<del>` and `<ins>` elements in the document are "resolved" before publication. This is possible after a successful AC vote (with the inclusion of the extra changes requested by the AC). See the formal [transition steps](https://www.w3.org/Guide/transitions2015?profile=REC&rec=substantive).


### [Class 4](https://www.w3.org/2023/Process-20230612/#class-4) changes 

These are published following the same approach as class 3 changes (the terms are slightly different). Note that we are not allowed to do that for the EPUB 3.3 Recommendations, but we _are_ allowed for the Audiobooks and Publication Manifest Recommendations.
