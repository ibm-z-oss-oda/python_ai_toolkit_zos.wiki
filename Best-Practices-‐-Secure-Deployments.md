The Python AI Toolkit for IBM z/OS (a.k.a "the Toolkit") is a library of packages that are used together with the 
[IBM Open Enterprise SDK for Python](https://www.ibm.com/products/open-enterprise-python-zos) to provide a runtime environment supporting AI and machine learning workloads on z/OS.  The SDK includes the Python interpreter and 
[pip package manager](https://pip.pypa.io/en/stable/getting-started/), which are the primary interfaces for interacting the packages of the Toolkit.  Through these interfaces, the Toolkit provides the common Python experience that users from other platforms will recognize.

Users of the z/OS platform manage software using 
[SMP/E (System Modification Program/Extended)](https://www.ibm.com/docs/en/zos/3.1.0?topic=zos-smpe), an essential tool that serves the same purpose as pip, but in a very different way.  The Python SDK is a no-cost component of z/OS, so it is installed and managed using SMP/E, like the other languages available on the platform.

The Toolkit is an offering that logically resides at the application layer of the software stack, and needs to be used and managed in a fundamentally different way.  This is the reason for using the pip package manager of the SDK rather than SMP/E.



## Integration with SPbD Process

## Same Goal, Different Means

## Package Signing and Hashing

## Storing and Curating Content in the Enterprise

## References