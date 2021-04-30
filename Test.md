# Primes.Common

<table>
<tbody>
</tbody>
</table>

### Primes.Common.Files.KnownPrimesResourceFile.Deserialize(path, file)

Reads a <a href="#primes.common.files.knownprimesresourcefile">Primes.Common.Files.KnownPrimesResourceFile</a> from a file.

| Name | Description |
| ---- | ----------- |
| path | *System.String*<br>Path of the file to read from. |
| file | *Primes.Common.Files.KnownPrimesResourceFile@*<br><a href="#primes.common.files.knownprimesresourcefile">Primes.Common.Files.KnownPrimesResourceFile</a> read from the given path. |

*System.ArgumentException:* 

*System.ArgumentNullException:* 

*System.IO.PathTooLongException:* 

*System.IO.DirectoryNotFoundException:* 

*System.IO.IOException:* 

*System.UnauthorizedAccessException:* 

*System.IO.FileNotFoundException:* 

*System.NotSupportedException:* 

*System.Security.SecurityException:* 

### Primes.Common.Files.KnownPrimesResourceFile.GenerateKnownPrimesResourceFromJobs(jobs)

Generates a <a href="#primes.common.files.knownprimesresourcefile">Primes.Common.Files.KnownPrimesResourceFile</a> from an array of <a href="#primes.common.files.primejob">Primes.Common.Files.PrimeJob</a>s.

| Name | Description |
| ---- | ----------- |
| jobs | *Primes.Common.Files.PrimeJob[]*<br>The jobs to be used to generate the <a href="#primes.common.files.knownprimesresourcefile">Primes.Common.Files.KnownPrimesResourceFile</a>. |

#### Returns

<a href="#primes.common.files.knownprimesresourcefile">Primes.Common.Files.KnownPrimesResourceFile</a> with the primes from the given <a href="#primes.common.files.primejob">Primes.Common.Files.PrimeJob</a> array.

### Primes.Common.Files.KnownPrimesResourceFile.Serialize(path)

Writes a <a href="#primes.common.files.knownprimesresourcefile">Primes.Common.Files.KnownPrimesResourceFile</a> to a file.

| Name | Description |
| ---- | ----------- |
| path | *System.String*<br>The path to write to. |

*System.ArgumentException:* 

*System.ArgumentNullException:* 

*System.IO.PathTooLongException:* 

*System.IO.DirectoryNotFoundException:* 

*System.IO.IOException:* 

*System.UnauthorizedAccessException:* 

*System.IO.FileNotFoundException:* 

*System.NotSupportedException:* 

*System.Security.SecurityException:* 

### Primes.Common.Files.PrimeJob.CheckJob(job, cleanDuplicates, message)

Checks if a <a href="#primes.common.files.primejob">Primes.Common.Files.PrimeJob</a> passes basic integrity tests.

| Name | Description |
| ---- | ----------- |
| job | *Primes.Common.Files.PrimeJob@*<br>A reference to the <a href="#primes.common.files.primejob">Primes.Common.Files.PrimeJob</a> to be checked. |
| cleanDuplicates | *System.Boolean*<br>Wether or not to remove duplicated values. (true = remove duplicates) |
| message | *System.String@*<br>A string containing the check log. |

#### Returns

A boolean representing wether or not the job passed all tests.

#### Remarks

This method will check for: parity (except for number 2), order, duplicated values and value in range.

### Primes.Common.Files.PrimeJob.CheckJobsInFolder(path, good, bad)

Checks all <a href="#primes.common.files.primejob">Primes.Common.Files.PrimeJob</a> files in a directory (and subdirectories) against basic integrity tests.

| Name | Description |
| ---- | ----------- |
| path | *System.String*<br>The path of the directory to be checked. |
| good | *System.Int32@*<br>The number of tests that indicate file integrity. |
| bad | *System.Int32@*<br>The number of tests that indicate file corruption. |

### Primes.Common.Files.PrimeJob.CleanJobsInFolder(path, good, bad)

Checks and cleans all <a href="#primes.common.files.primejob">Primes.Common.Files.PrimeJob</a> files in a directory (and subdirectories) against basic integrity tests, removing any duplicated values.

| Name | Description |
| ---- | ----------- |
| path | *System.String*<br>The path of the directory to be checked. |
| good | *System.Int32@*<br>The number of tests that indicate file integrity. |
| bad | *System.Int32@*<br>The number of tests that indicate file corruption. These may include corrected duplicated values. |

### Primes.Common.Files.PrimeJob.Deserialize(path)

Reads a <a href="#primes.common.files.primejob">Primes.Common.Files.PrimeJob</a> from a file.

| Name | Description |
| ---- | ----------- |
| path | *System.String*<br>Path of the file to read from. |

#### Returns

<a href="#primes.common.files.primejob">Primes.Common.Files.PrimeJob</a> read from the given path.

*Primes.Common.Files.PrimeJob.IncompatibleVersionException:* Thrown when attempting to deserialize a <a href="#primes.common.files.primejob">Primes.Common.Files.PrimeJob</a> of an incompatible version.

*System.ArgumentException:* 

*System.ArgumentNullException:* 

*System.IO.PathTooLongException:* 

*System.IO.DirectoryNotFoundException:* 

*System.IO.IOException:* 

*System.UnauthorizedAccessException:* 

*System.IO.FileNotFoundException:* 

*System.NotSupportedException:* 

*System.Security.SecurityException:* 

### Primes.Common.Files.PrimeJob.GenerateJobs(start, countPerJob, jobCount, startingBatch, jobsPerBatch)

Generates a <a href="#primes.common.files.primejob">Primes.Common.Files.PrimeJob</a> array from the given arguments.

| Name | Description |
| ---- | ----------- |
| start | *System.UInt64*<br>The first number to be checked. |
| countPerJob | *System.UInt64*<br>The amount of numbers to be checked per job. |
| jobCount | *System.UInt64*<br>The number of jobs to generate. |
| startingBatch | *System.UInt32*<br>The batch number for the first job batch. |
| jobsPerBatch | *System.Int32*<br>The number of jobs to be grouped per batch. |

#### Returns

<a href="#primes.common.files.primejob">Primes.Common.Files.PrimeJob</a> array containing the generated jobs.

*System.ArgumentException:* Thrown when jobsPerBatch is smaller than one.

### Primes.Common.Files.PrimeJob.PeekStatusFromFile(path)

Checks what the status of a certain <a href="#primes.common.files.primejob">Primes.Common.Files.PrimeJob</a> file is.

| Name | Description |
| ---- | ----------- |
| path | *System.String*<br>The path to the file to read from. |

#### Returns

<a href="#primes.common.files.primejob.status">Primes.Common.Files.PrimeJob.Status</a> representing the status of the checked <a href="#primes.common.files.primejob">Primes.Common.Files.PrimeJob</a> file.

*Primes.Common.Files.PrimeJob.IncompatibleVersionException:* Thrown when attempting to peek status from a <a href="#primes.common.files.primejob">Primes.Common.Files.PrimeJob</a> of an incompatible version.

*System.ArgumentException:* 

*System.ArgumentNullException:* 

*System.IO.PathTooLongException:* 

*System.IO.DirectoryNotFoundException:* 

*System.IO.IOException:* 

*System.UnauthorizedAccessException:* 

*System.IO.FileNotFoundException:* 

*System.NotSupportedException:* 

*System.Security.SecurityException:* 

### Primes.Common.Files.PrimeJob.Serialize(path)

Writes a <a href="#primes.common.files.primejob">Primes.Common.Files.PrimeJob</a> to a file.

| Name | Description |
| ---- | ----------- |
| path | *System.String*<br>The path to write to. |

*Primes.Common.Files.PrimeJob.IncompatibleVersionException:* Thrown when attempting to write a <a href="#primes.common.files.primejob">Primes.Common.Files.PrimeJob</a> of an incompatible version.

*System.ArgumentException:* 

*System.ArgumentNullException:* 

*System.IO.PathTooLongException:* 

*System.IO.DirectoryNotFoundException:* 

*System.IO.IOException:* 

*System.UnauthorizedAccessException:* 

*System.IO.FileNotFoundException:* 

*System.NotSupportedException:* 

*System.Security.SecurityException:* 
