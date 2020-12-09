# Performance

How heavy is it?

## Memory profile

In a worst case scenario, a few dozens of MB at worst. The program never maintains a cache of stream data by default, so low memory usage is expected.

Symfony\Process once had this problem, where a string would hit it's 2GB memory limit. It was fixed and validated in [early Jan 2016](https://github.com/symfony/symfony/issues/17390). Crayon leverages Symfony for broader compat and it's storied history in production.

 * Processes have a default timeout of 2 days, which is a sane default for extended weekend-long scripts
 * [disableOutput](https://github.com/symfony/symfony/issues/17390#issuecomment-172683654) is called to ensure no internal buffering gets built up by default.

A thinner implementation without using Symfony might be desirable.
