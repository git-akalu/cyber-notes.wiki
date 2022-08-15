struct DATE date = { 2012, 12, 21 };

This initiator is equivalent to the following sequence of assignments:

date.year = 2012;

date.month = 12;

date.day = 21;

The initiator of this form is functionally equivalent to the following assignments:

strcpy(he.name, "Bond");

he.time = 3.5;

he.recent_chapter = 4;

he.last_visit.year = 2012

he.last_visit.month = 12;

he.last_visit.day = 21;

Due to the completeness of the inner initializer, it can be written in the following, simplified form:

struct STUDENT he = { "Bond", 3.5, 4, 2012, 12, 21 };

What happens when we apply an “empty” initializer?

strruct STUDENT nobody = {};

Here's the answer:

strcpy(nobody.name, "");

nobody.time = 0.0;

nobody.recent_chapter = 0;

nobody.last_visit.year = 0;

nobody.last_visit.month = 0;

nobody.last_visit.day = 0;



taken from: edube.org