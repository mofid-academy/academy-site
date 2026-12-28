# academy-site
Mofid Academy site deployment for emofidacademy.ir

The owner menu on /home/ links to the Studio and video management pages on the same origin. The exam card opens /Academy-Exam/Admin/ in a separate tab and keeps its independent sign-in.

The shared session module handles device sign-out checks. Publish it together with the account and home entries.

The owner session card opens /?account=sessions on the current domain.

## Studio deployment

Both /learning-studio/academy/ and /learning-studio/academy/admin.html use the same studio-loader.js from mofid-academy/learning-studio. Publish the loader with both versioned entry pages so the right-hand navigation, profile illustrations and course actions stay in sync across domains. The faceless headset icons use a local color palette without requesting an external avatar service. Both Studio panels use the RTL arrow-fill action to resume a course.
