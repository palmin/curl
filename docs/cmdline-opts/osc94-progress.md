---
c: Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
SPDX-License-Identifier: curl
Long: osc94-progress
Help: Enable OSC 9;4 progress reporting
Category: verbose
Added: 8.13.0
Multi: boolean
See-also:
  - no-progress-meter
  - progress-bar
Example:
  - --osc94-progress -O $URL
---

# `--osc94-progress`

Enable OSC 9;4 progress reporting using terminal escape sequences. This allows
compatible terminals and terminal multiplexers to display progress information
in their UI.

This option outputs special escape sequences (OSC 9;4) that some terminals can
interpret to show progress bars or other progress indicators. The sequences are
sent to stderr alongside any normal progress output. These sequences follow the
ConEmu specification:
https://conemu.github.io/en/AnsiEscapeCodes.html#ConEmu_specific_OSC

Note that this is the negated option name documented. You can thus use
--no-osc94-progress to disable this progress reporting again.