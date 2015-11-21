### Overview

Background jobs are processed via the [Sucker Punch](https://github.com/brandonhilkert/sucker_punch) library. It's a light, Active Job compatible, Celluloid-based job queue solution that doesn't pull in any additional dependencies. The downside to this library is that it runs entirely in memory so jobs could be dropped if the application crashes. However, because the scope of the application does not include any type of work that would require a high degree of job durability this library is a good compromise if it means dropping Redis (or any other database) as a requirement.

### Active Job

Active Job provides a generic interface to managing background jobs for Rails. Sucker Punch is supported but delaying work is not. The [whenever](https://github.com/javan/whenever) gem is used to control timed execution of jobs.

See: [[Meetup Integration|meetup-integration]]