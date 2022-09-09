This page summarizes some facts to consider when giving shape to ADS project scope:

## About flow charts

- Existing types of flow charts provide a high level depiction of the entity to represent but they do not carry enough detail as to generate an implementation. Basically they are used as informative vehicles for a team, organization, etc.

- A typical example is that of business process modeling where analysts build a diagram in BPMN and hand it to developers for actual materialization. Even with sophisticated business process tools, there seems not to be a way to fully automate the conversion of these diagrams to code

- The exception to this are the kind of flow charts used by programming students when they are beginning, but IMO that's impractical, somewhat annoying, and too low-level

## Agama flow facts

- The Agama `Call` directive plays a major role in any flow. Most of times developers need to delegate something to Java

- Similarly, building templates require you to have minimal HTML/CSS skills

- So, the user of this tool has to have some development background? If not, could we offer means to create "drafts" that depict flows' generalities and then make the skilled user turn them into real executable flows (in the lines of BPM practices)?

## How did Forgerock make it?

- They offer high-level [components](https://backstage.forgerock.com/docs/am/7/authentication-guide/auth-node-configuration-hints.html) to drag and drop

- In a diagram (authentication tree) only makes use of branching based on fixed components' outcomes

- In diagrams, it looks like components have no inputs (only configuration parameters). They kind of grab their inputs from contextual data (i.e. they are aware of things that ocurred previously in a flow execution). As an example, e-mail sender knows where to send the message (user's inbox) but this is not explicit in the diagram...



 avoid usage of 

## Questions

Let's think about things like:

- 
