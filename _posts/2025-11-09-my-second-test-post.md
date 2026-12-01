---
layout: post
title: "Signatures: Part 1"
date: 2025-11-09
---


Recently I’ve been thinking about signatures. And I’m not talking about that little scribble you make at the end of legal documents. Oh no.

By signatures, I mean in a much more general sense – signatures as an indication of a unique identity. For example, your name, face, and mannerisms together form a unique signature that your friends and colleagues use to separate you from other people.

We use signatures to distinguish one thing from another similar thing.

At first thought signatures may seem like a weird topic to write a post about (the overall idea seems quite mundane, after all), but I can say without exaggerating that after a bit more thinking, the concept of signatures can offer you a string of very interesting ideas which might change how you perceive perception itself. 

Before we begin, I’d like to emphasise that this post is still a work in progress, and hence is likely to keep evolving as I discover further ways of thinking about the topic. All ideas and conclusions expressed here are my own, and are the result of a series of thought exercises I gave myself to work upon while exploring the subject. Since the ideas are novel to me, I had to come up with a fair bit of terminology to represent some of the recurring concepts. These terms eventually formed the backbone of the more complex ideas, and made it much easier for me to think about them.

Most of these terms will now be covered in the first part, i.e the Foundation.

Let’s get cracking.

Part 1: Foundation

Definition

You’ll agree that any object has a set of attributes, or features, associated with it:
• An A4 sheet of paper has many features – colour, dimensions, shape, texture, etc.
• A skyscraper has other additional features – name of the building, average wind speed at the top floor, average number of people inside, etc.
Now imagine a set containing all the possible features of an object type. Let’s call it the Base Set.
A signature for a particular object type is nothing but a smaller set of features selected from this Base Set. Alternatively, in mathematical jargon, I could say:
A signature is simply a subset of the Base Set for an object type.
Simple, right? But then an immediate question pops up:
Which particular features are selected to be a part of the subset? And who selects them?
Good question. It’s you, the discriminating agent, who selects the features. Why you select those particular features will depend on the basis for the discrimination itself.

First of all, I wanted to be a bit more rigorous in defining the term “signature”, in order to separate my generalised meaning of the word from the well-understood colloquial meaning. So here’s my definition:

Any kind of thing can be described along a list of attributes. An A4 sheet has a colour, a size, a weight, a texture. A skyscraper has a height, a name, a floor count, the wind speed at its roof. Gather every attribute a type of thing could be described by, and you have its Base Set.
Two words need keeping apart. An attribute is a dimension: colour, size. A value is where one particular item sits on it: ochre, 3 cm. Two chips share their attributes; they differ in their values.
A signature makes a choice of attributes, with a second choice inside each one: how finely to read it. Colour read as "yellow or not" is a different tool from colour read as one of twenty shades. So:
A signature is a subset of the Base Set, with a granularity chosen for each attribute in it.
Two items are told apart when their values on the signature's attributes differ.


Who picks, and against what
Signatures don't come attached to objects. Someone picks them: the discriminating agent, whoever needs to tell things apart, for their own reasons. A signature belongs to an agent doing a task, not to the thing being looked at.
The task has two parts. One is the goal. The other, easy to miss, is the contrast set: the things the item must be told apart from. Your friend is easy to pick out of a crowd of strangers and hard to pick out next to their twin. Same friend, same goal, different contrast set, different signature needed.
The contrast set also separates two jobs that look alike:
• Classification asks what kind of thing this is. Is this a chip, or the bag, my finger, a crumb? The contrast set is other kinds of thing.
• Identification asks which one this is. The contrast set is other chips.
Eating from a bag is classification. Being handed two chips and asked how they differ is identification. Most of everyday perception is classification, which is cheap. Identification is rarer and costs more.
Why some attributes earn a place
An attribute helps only if it varies across the contrast set. Every A4 sheet is 210 × 297 mm, so size can't tell one A4 sheet from another. It can only tell A4 from A5. In the wrong contrast set, an attribute carries nothing.
The second test is redundancy. If every twisted chip is also a small chip, checking both tells you no more than checking one. Two attributes that always move together count as one.
So this is the real answer to "which features get picked?": the ones that vary across the contrast set and don't repeat each other.
Resolution
Resolution is the number of distinguishable groups a signature splits the contrast set into, measured in bits:
\text{resolution} = \log_2(\text{number of distinguishable groups})
One bit splits things in two. Two bits give four groups, three give eight, ten give about a thousand. Picking out one item among N takes at least log₂ N bits.
Resolution has two dials, and both multiply the number of groups:
• Breadth: how many attributes you check.
• Granularity: how finely you read each one. Colour read as 2 shades gives 2 groups; read as 4 shades, it gives 4.
A worked example. A bag holds 32 chips. Picking out any single one takes log₂ 32 = 5 bits.
• Check size (small, large), shape (flat, twisted) and colour (yellow, ochre). At best that's 2 × 2 × 2 = 8 groups, or 3 bits. About four chips share each group, so you can't name every chip.
• Add "burnt spot or not": 16 groups, 4 bits. Still short.
• Now read colour as four shades instead of two: 2 × 2 × 4 × 2 = 32 groups, 5 bits. Just enough, if the chips spread evenly.
Those numbers are ceilings. If every chip is the same colour, colour adds 0 bits. If size and shape always go together, they add 1 bit between them, not 2. The tests from the previous section decide how much of the ceiling you actually get. (When the groups are uneven, the precise measure is the entropy of the split. The log₂ of the count is its upper limit.)
The task sets the resolution
A goal doesn't need every item separated. It needs only the differences that change what you'd do. When you choose a pizza, the price, size and toppings change your choice; the pattern of bubbles in the crust doesn't. So a goal draws its own split on the contrast set, putting items you'd treat the same in one group.
A signature is sufficient for a goal when it never lumps together two items the goal needs kept apart. In maths terms, its split must be at least as fine as the goal's split (a refinement of it). Finer is allowed. It just buys nothing.
That gives the main result of this part:
The resolution a task needs is set by the goal and the contrast set, not by the object.
• Picking a pencil from a box: 1 bit, pencil or not. Any pencil will do.
• Choosing a pizza: a few bits, enough to sort the options by price, size and toppings.
• An F1 driver taking a corner: many bits on grade, camber, grip and braking point, because each one changes what the car should do. A spectator watching the same corner needs about one bit: is my driver ahead?
That's why things seem to gain detail as they matter more. The object hasn't changed. The goal now splits it more finely.
Why we pick the coarsest signature that works
Given a choice, an agent uses the coarsest sufficient signature. Every extra bit costs something: a moment of looking, a slice of attention, a slot in working memory. Those are scarce, and spending them on distinctions the goal ignores leaves less for the ones it needs.
It's tempting to make this about energy. The brain is about 2% of body mass and uses about 20% of the body's resting energy, so evolution had reason to economise. But hard thinking barely raises the brain's energy use above rest. The real budget is time and attention, and that budget is tight enough to explain the pattern on its own.
Two things complicate the simple rule:
1.  Mistakes don't cost the same. Taking a stick for a snake costs you a jump. Taking a snake for a stick can cost your life. Where one error is far worse, agents pay for extra bits, or raise the alarm on weaker evidence. The resolution chosen depends on the cost of being wrong as well as the cost of looking.
2.  The coarse signature isn't the only thing running. You don't check chips for colour while eating, yet a blue chip would stop you at once. Underneath the cheap signature, perception keeps watching for anything that breaks what it expects. When something does, it switches to a finer one.
So the fuller rule is: run the coarsest sufficient signature, and escalate on surprise.
Where this sits
None of these pieces is new on its own, and it's worth saying where each comes from:
• Eleanor Rosch (1970s): people default to "basic-level" categories like chair, not furniture or kitchen chair, because those give the most information for the least effort. She called it cognitive economy. It's the coarsest-sufficient rule, applied to categories.
• Amos Tversky (1977): similarity as overlap between sets of features. That's the Base Set picture.
• Herbert Simon: satisficing, choosing what's good enough over what's best.
• Lawrence Barsalou: categories built on the spot around a goal ("things to save from a fire"). That's goal-dependence.
• Claude Shannon: bits as a measure of how many alternatives a message rules out.
What this series aims to add is one vocabulary that ties these together (signature, contrast set, resolution in bits, sufficiency) and to use it on questions those sources treat separately. The later parts have to earn that claim.
Terms at a glance
Term
Meaning
Base Set
Every attribute a type of item can be described by
Attribute
A dimension of description (colour, size)
Value
Where one item sits on an attribute (ochre, 3 cm)
Signature
The attributes an agent checks, each read at a chosen granularity
Discriminating agent
Whoever needs to tell items apart, and for what goal
Contrast set
The items something must be told apart from
Classification / identification
Telling what kind vs. telling which one
Resolution
log₂ of the number of groups a signature splits the contrast set into
Sufficient signature
One that never lumps together items the goal needs kept apart
The parts that follow put this vocabulary to work.
