Welcome to the Collisionhook wiki!

# Important safety knowledge note (found 12/27/2022)

If compiling under Ubuntu and default development tool versions, since its version 22.04, the CollisionHook extension causes a crash when SRCDS starts and Accelerator (SM extension) tries to upload any minidump from a previous crash. Used SM 1.11 in the test (but may be irrelevant).

Possibly this could even be a more general issue due to ABI incompatibilities (or the like) between both versions. I checked the executed Clang versions were as following in each Ubuntu one, as of related runs from my Azure DevOps pipeline:

* Ubuntu 20.04 (OK) > Clang 11.0
* Ubuntu 22.04 (crashing) > Clang 14.0
