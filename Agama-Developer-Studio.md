This page summarizes some facts to consider when giving shape to ADS project scope:

## About flow charts

- Existing types of flow charts provide a high level depiction of the entity to represent but they do not carry enough detail as to generate an implementation. Basically they are used as informative vehicles for a team, organization, etc.

- A typical example is that of business process modeling where analysts build a diagram in BPMN and hand it to developers for actual materialization. Even with sophisticated business process tools, there seems not to be a way to fully automate the conversion of these diagrams to code

- The exception to this are the kind of flow charts used by programming students when they are beginning, but IMO that's impractical, somewhat annoying, and too low-level

## Agama flow facts

- The Agama `Call` directive plays a major role in any flow. Most of times developers need to delegate something to Java

- Similarly, building templates requires having minimal HTML/CSS skills

- So, the user of this tool has to have some development background? If not, could we offer means to create "drafts" that depict flows' generalities and then make the skilled user turn them into real executable flows (in the lines of BPM practices)?

- Comparing the flows written in Agama so far, I haven't detected any common patterns we could make candidates for re-use. In Agama, re-use occurs at the flow level

## How did Forgerock make it?

- They offer high-level [components](https://backstage.forgerock.com/docs/am/7/authentication-guide/auth-node-configuration-hints.html) (authentication nodes) to drag and drop

- A diagram (authentication tree) only makes use of branching based on fixed components' outcomes

- In diagrams, it looks like components have no inputs (only configuration parameters and outputs). They kind of grab their inputs from contextual data (i.e. they are aware of things that ocurred previously in a flow execution). Examples:

   - *E-mail sender* knows where to send the message to (user's inbox) but this is not explicit in the diagram...
   - *OTP collector* verifies the code the user entered is the same as the code generated a couple of steps ago. Somehow this component knows the generated OTP

- The above suggests draggable components hold logical dependencies and must be chained in some specific order. Thus, they are not exactly isolated units of work

- It seems this design allows Forgerock to get rid of lower-level mechanisms like variables and expressions in order to transport and evaluate data, resulting in pretty compact diagrams. I merely see branching and retry jumps (like C's `switch/case` and `goto`)

- It is uncertain how or if they even handle less happier paths, like missing data or component crashes

