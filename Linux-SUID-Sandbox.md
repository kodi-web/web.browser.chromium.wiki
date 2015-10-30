# Linux SUID Sandbox

We need a SUID helper binary to turn on the sandbox on Linux. This becomes normally installed on the same place as the add-on library itself.

After add-on installation must be one time in Kodi the super user password inserted to allow correct rights of them.

*<p align="center"><img src="help.CAddonGUIDialogProgress.png" width="640" height="480"></p>*


## `SUID` helper executable
The `SUID` helper binary is called `chrome_sandbox` and must be separately from the main 'web.browser.chromium' add-on.

In order for the sandbox to be used, the following conditions must be met:
*   The sandbox binary must be executable by the Chromium add-on process.
*   It must be `SUID` and executable by other.

## Linux Sandboxing
Chromium uses a multiprocess model, which allows to give different privileges
and restrictions to different parts of the browser. For instance, we want
renderers to run with a limited set of privileges since they process untrusted
input and are likely to be compromised. Renderers will use an IPC mechanism to
request access to resource from a more privileged (browser process).
You can find more about this general design
[here](http://dev.chromium.org/developers/design-documents/sandbox).
We use different sandboxing techniques on Linux and Chrome OS, in combination,
to achieve a good level of sandboxing. You can see which sandboxes are currently
engaged by looking at chrome://sandbox (renderer processes) and chrome://gpu
(gpu process).
We have a two layers approach:
*   Layer-1 (also called the "semantics" layer) prevents access to most
    resources from a process where it's engaged. The setuid sandbox is used for
    this.
*   Layer-2 (also called "attack surface reduction" layer) restricts access from
    a process to the attack surface of the kernel. Seccomp-BPF is used for this.

------

[Detailed Chromium Linux Sandboxing description](https://chromium.googlesource.com/chromium/src/+/master/docs/linux_sandboxing.md)