.. _user-guide.analysis-view:

Analysing Job Performance
=========================

.. versionadded:: cylc-ui 1.6.0

   The Analysis View.

.. versionchanged:: cylc-flow 8.7.0, cylc-uiserver 1.12.0

   Added the Max RSS and CPU time metrics, and the Cylc job profiler which
   records them.

The Cylc GUI includes an **Analysis View** which presents statistics about
the :term:`jobs <job>` that have been run by a workflow. It can be used to
spot slow, inefficient or memory-hungry tasks, and to help choose suitable
resource requests (e.g. wall-clock and memory
:cylc:conf:`directives <flow.cylc[runtime][<namespace>][directives]>`)
for your tasks.

The data shown in the Analysis View is read from the
:ref:`workflow database <Workflow Run Databases>`, so statistics are available
even if the workflow is stopped.


Metrics
-------

Use the drop-down menu at the top of the view to choose which metric to
display:

Queue times
   The time from job submission to job start (i.e. time spent waiting in the
   job runner's queue).

Run times
   The time from job start to job completion (i.e. the wall-clock time spent
   running the job).

Total times
   The time from job submission to job completion (queue time + run time).


Max RSS
   The maximum amount of physical memory used by the job.
   See :ref:`below <user-guide.analysis-view.max-rss>` for an exact
   definition.

CPU time
   The total amount of processor time consumed by the job.
   See :ref:`below <user-guide.analysis-view.cpu-time>` for an exact
   definition.

The Max RSS and CPU time metrics are only available for jobs run on platforms
with the :ref:`Cylc job profiler <user-guide.analysis-view.profiler>`
active.


.. _user-guide.analysis-view.max-rss:

Max RSS
^^^^^^^

**RSS** (Resident Set Size) is the amount of a job's memory which is held in
physical memory (RAM). It does not include memory which has been swapped out
to disk, or memory which has been reserved (allocated) but never used.

**Max RSS** is the maximum
RSS value recorded over the lifetime of a :term:`job`, i.e. the largest
amount of physical memory used by the job at any one time.

.. note::

   Max RSS is a *per-job* value. The statistics shown in the Analysis View
   (minimum, quartiles, mean and maximum) are calculated across the Max RSS
   values of a task's succeeded jobs at *all cycle points*. For example, the
   "Min" value for task ``foo`` is the smallest Max RSS recorded by any
   succeeded job of ``1/foo``, ``2/foo``, ``3/foo``, etc. Failed jobs (e.g.
   ones which were later retried) are not included.

In Cylc, Max RSS is measured by the
:ref:`Cylc job profiler <user-guide.analysis-view.profiler>` as follows:

* It is the memory used by **all** processes in the job's
  `control group (cgroup) <https://docs.kernel.org/admin-guide/cgroup-v2.html>`_,
  i.e. the job script and any child processes it starts, not just a single
  process.
* It counts only *anonymous* memory. See
  `the Linux kernel docs <https://docs.kernel.org/admin-guide/mm/concepts.html#anonymous-memory>`__
  for what this includes.
* The value is *sampled* at the profiler's
  :cylc:conf:`polling interval
  <global.cylc[platforms][<platform name>][profiler]polling interval>`
  and the largest sample is kept. Very short-lived memory spikes which occur
  between samples may therefore not be captured, so the reported Max RSS is a
  lower bound on the true maximum memory usage.
* Values are recorded in bytes and displayed in binary units
  (KiB, MiB or GiB, where 1 KiB = 1024 bytes).


.. _user-guide.analysis-view.max-rss.source:

Where the Max RSS Value Comes From
""""""""""""""""""""""""""""""""""

The Linux kernel keeps memory accounting statistics for every cgroup in a
file called ``memory.stat``. The profiler finds the job's cgroup by reading
``/proc/<pid>/cgroup`` for its own process (the profiler runs inside the
job's cgroup), then reads the ``memory.stat`` file for that cgroup from the
directory given by
:cylc:conf:`global.cylc[platforms][<platform name>][profiler]cgroups path`
(default ``/sys/fs/cgroup``):

.. list-table::
   :header-rows: 1

   * - cgroups version
     - File read
     - Field used
   * - v2
     - ``<cgroups path>/<job cgroup>/memory.stat``
     - ``anon``
   * - v1
     - ``<cgroups path>/memory/<job cgroup>/memory.stat``
     - ``total_rss``

On each poll the profiler reads this field and, if it is larger than any
value seen previously, records it. The value reported as Max RSS is the
largest value read.

.. tip::

   This is the same cgroup memory accounting which the kernel's Out Of
   Memory (OOM) mechanism uses to enforce a job's memory limit, rather than
   an estimate from a separate tool. Max RSS can therefore be used as a
   reliable guide when reducing the amount of memory requested for a job,
   without accidentally causing the job to be killed for running out of
   memory. Leave some headroom above the Max RSS of previous runs to allow
   for short spikes between samples and for the non-anonymous memory
   described in the notes below.

.. note::

   If a job is killed by the OOM killer, its Max RSS may be *lower* than the
   job's memory allocation. The profiler only records the value from its most
   recent poll, and the job may have been killed before the next poll
   captured the final rise in memory usage. Reducing the profiler's
   :cylc:conf:`polling interval
   <global.cylc[platforms][<platform name>][profiler]polling interval>`
   makes this less likely, but it cannot be ruled out entirely.

.. note::

   Max RSS is a measure of memory *used*, not memory *requested*.
   Job runners such as Slurm and PBS will typically kill a job which
   exceeds its memory request, so it is advisable to request somewhat more
   memory than the Max RSS of previous runs.

When viewing Max RSS in the box plot, the memory limit of the job's cgroup
(the memory allocated to the job, read from ``memory.max``) is shown as a
red line where it is available, making it easy to compare memory usage
against the memory requested. The memory allocation is only available on
systems using cgroups v2.


.. _user-guide.analysis-view.cpu-time:

CPU Time
^^^^^^^^

**CPU time** is the total time that processors spent executing the job's
processes (both user and system time), summed across all processes in the
job's cgroup and across all CPU cores.

It is read from the ``usage_usec`` field of the cgroup's ``cpu.stat`` file
(cgroups v2) or from ``cpuacct.usage`` (cgroups v1) when the job finishes.

CPU time differs from run time (wall-clock time):

* A single-threaded job which spends time waiting (e.g. for I/O) will have a
  CPU time *less* than its run time.
* A parallel or multi-threaded job may have a CPU time *greater* than its
  run time, e.g. a job which keeps 4 cores busy for 10 minutes will have a
  CPU time of approximately 40 minutes.

Comparing CPU time against run time multiplied by the number of cores
requested gives an indication of how efficiently a job uses the cores it
has been allocated.

When the CPU time metric is selected, the **Total CPU Time** consumed by all
profiled jobs shown in the view is displayed at the top of the view.


Displays
--------

The Analysis View offers three displays:

Table
   Shows summary statistics for each task name: the mean, minimum, lower
   quartile (Q1), median, upper quartile (Q3) and maximum value of the
   selected metric across the task's succeeded jobs at all cycle points
   (plus the standard deviation for the timing metrics). If each task has
   only one succeeded job, a single value is shown instead.

Box plot
   Shows the distribution of the selected metric for each task name (across
   all cycle points) as a box-and-whisker plot.

Time series
   Plots the selected metric for each job against :term:`cycle point`,
   which is useful for spotting trends or changes in behaviour over time.


.. _user-guide.analysis-view.profiler:

The Cylc Job Profiler
---------------------

Max RSS and CPU time are collected by the Cylc job profiler, a lightweight
process which Cylc starts alongside each :term:`job` (within the
:ref:`job script <JobScripts>`). The profiler:

1. Locates the cgroup that the job is running in (under
   :cylc:conf:`global.cylc[platforms][<platform name>][profiler]cgroups path`).
2. Polls the cgroup's memory statistics every
   :cylc:conf:`global.cylc[platforms][<platform name>][profiler]polling interval`,
   keeping track of the maximum value (the Max RSS).
3. When the job finishes (successfully or otherwise), reads the total CPU time
   and the memory allocation from the cgroup, then sends the results back to
   the :term:`scheduler` as a task message which is stored in the workflow
   database.

The profiler requires a job runner which places each job in its own cgroup,
for example Slurm or PBS when configured to use cgroups. Both
cgroups v1 and cgroups v2 are supported (note the memory allocation is
only available with cgroups v2).

The profiler is configured per :term:`platform` in the
:cylc:conf:`global.cylc[platforms][<platform name>][profiler]` section, see
:ref:`ProfilingConfigurations` for details.

.. note::

   If a job finishes very quickly, the profiler may not have time to take a
   memory sample, in which case Max RSS and CPU time will be reported as
   zero.

   On platforms where jobs do not run in their own cgroup, the profiler will
   not be able to report meaningful values for individual jobs and should be
   deactivated by setting
   :cylc:conf:`global.cylc[platforms][<platform name>][profiler]activate`
   to ``False``.
