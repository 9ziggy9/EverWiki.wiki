Proposed database schema is as follows.

To each user is several notes and notebooks. Notes and notebooks represent a many-to-many relationship expressed through a join table called topics.

I am a bit unsure how to resolve the issue of notebooks and notes themselves pertaining to several topics; perhaps a additional nullable foreign keys are necessary. Further research needed.

EDIT: I don't believe this to be a problem; given multiple topics one can simply generate multiple notebooks with their associated notes and combine them.

For example, suppose we wish to generate a notebook on from the topics of "Javascript" and "functions", we could generate each independently and combine them in userland.

![](https://i.imgur.com/y4wsCNU.png)