# Sentry scheduling policies

## current state of art

By now, Sentry kernel implements two scheduling policies (one to be chosen at config time):

   - FIFO scheduler, basic model, with no priority
   - RRMQ scheduler, being a round-robin scheduling with per-task quantum, including task priority for election and quantum for duration

## about hierarchical scheduling

Sentry-kernel already hold a specific flag at task level configuration, denoted *domain*. By now:

   - this flag is not used
   - a task only hold one *domain* flag

Multiple considerations can be made based on the notion of domain, moving forward upto the ARINC653 scheduling model.

To begin with, a domain-based hierarchical scheduling can be considered:

   - the domain identifier define the scheduler context in which a task job is instantiate
   - domains are scheduled in a basic FIFO way

Such an initial hierarchical scheduling allows to define domain priority/task priority hierarchical scheduling. This allows, for example, to guarantee that a low consuming task (e.g. long period and short quantum) of a higher priority domain will be executed with a very short latency, whatever other, lower priority domain(s) task(s) consumption.
This can be interesting, for e.g. for software watchdogs or security tasks.

Note: this hierarchical scheduling do not achieve the ARINC653 principles as it only allows high reactivity of a given job, but without temporal predictable guarantees for any others.

## ARINC653 scheduling

When using hierarchical scheduling for domains, the domain scheduler can be a TDM (Time Division Multiplexing) scheduling, that is based on two main concepts:

   - the TDM frame length, defining the reproductible sequence duration. This frame is temporarily decomposed in one or more time partitions associated to a domain. The time frame repeats itself continuously.
   - the TDM time partitions, that are scheduled during the time frame. These partitions holds a given domain task set scheduling, for a fixed duration. The executed task set scheduling is then made from the begining to the end of the time partition, in which the inside partition scheduer (e.g. RRMQ) is executed, and is preempted as soon as the time partition finishes, moving the ball to the next time partition's task set. This means that even if the currently executed job quantum is not reached when the time partition finishes, it is preempted.

TDM+RRQM per domain scheduling is not algorithmically complex, but it requires an easy to understand configuration tooling so that the system integrator is able to (ideally graphically) define a TDM frame, defining:

   - the frame duration (in ms)
   - the number of partition (which can be equal or bigger that the number of existing domains)
   - the duration and the associated domain of each partition

There can be one or more partition per domain, allowing multiple time partition for the very same domain, separated by another domain dedicated time partition.

In a MILS model based on ARINC653 scheduling, domains should not be able:

   - to communicate
   - to be executed concurrently

In a MLS model, tasks from different domains can be able to communicate using the kernel IPCs, signal or SHM though.
It is possible to consider multiple behaviors:

### fully separated domains

domains do not discuss, and can't be executed concurrently, even in a SMP mode. In SMP mode, this means that, in a simple vision, the very same frame is executed in all cores. When using mono-threaded jobs, like in sentry, there is no job reentrency risk, but allows collaborative job of the same domain to exchange.

A slightly more complex model would allow per-core time frame, while disallowing two domains to be executed at the same time. Here again, it is a configuration time analysis

Each core having its own scheduling model, a job scheduling should be scheduling in a single core at a time, and as a consequence being scheduled in one of the core at a time. This would be the implementation of the schedule() function that would assign the job to the correct sheduling queue. This selection can be naive (first one or current core) or smarter (less consuming queue, based on the scheduling queue total quantum, time-nearer queue if associated domain not currenty schedule, or various other policies that generates different impacts). The consideration for tolerence margin at schedule() time can also be considered, yet requires the notion of hard real-time task properties including the cost, load and period to detect potential tolerance that can be consummed.

## multi-domain tasks

A given task may be able to switch from one domain to another, starting with a base domain as initial time frame. This means that such a job can request a domain changing through a dedicated syscall, that preempt the current job and instanciate a new job in another domain.
Such a mechanism in interesting in the way that these tasks behave as "proxies" between domains, moving from one domain to another to transmit or receive informations from other job of the same domain.

There is, in SMP mode, a constraint to ensure that such a job never spawn two threads. The syscall must always prempt the current thread before scheduling it again based on above selection polic(ies).

## hierarhical scheduling roadmap

The goal in Sentry is to support, to begin with, the easy `FIFO/RRMQ` hierarchical scheduling policy. At FIFO level scheduler, domain schedulers are schedule, using domain id as priority (the higher the bigger for example, to stays homogeneous with the RRMQ priority model).
FIFO scheduling do not hold quantum notion, and means that a higher domain always consume the CPU core while there is at least one task eligible. In this model, only long-period short-cost tasks can be considered without generating a huge impact on the overall system reactivity.

In a second time, the notion of TDM scheduling with a easy time framing model can be considered, with the very same number of time partitions as number of domain. This means that each domain is executed exaclty in one single time partition of the global time frame. No job domain switching is considered here. The time frame can be calculcated as the sum of the time partitions duration. A shortcut can also be considered in a basic ordering of domains, from the highest to the lowest. Alhtough, this (easy) model is not the smarter in various cases. 

To continue with, if the SMP support is integrated to Sentry (for some multi-core RV32 or Thumbv7/8m SoCs) is integrated, the per-core time framing will be required (by mirroring to start with, by per-core time frame as an enhancement.

The domain switching can be considered later on.
