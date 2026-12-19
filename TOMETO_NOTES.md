# Tometo 1.0.0-alpha01

- Original MIT license retained. No changes to account eligibility, OAuth scopes, server endpoints, model choice, or session limits.
- Separate application ID allows Tometo to coexist with original Joyride and avoids needing upstream's signing key. New install requires its own sign-in and explicit permissions.
- Accessibility wait increased from 5 to 15 seconds, polling every 500 ms while the activity is visible. A Start request remains one-shot.
- Clear stale Accessibility instance on service destruction; identity guard prevents an old service clearing a newer instance.
- Distinguish sign-in failure from Skydive entitlement denial; handle cancelled screen capture and foreground-service launch exceptions.
- Test target: iQOO Neo 6 5G (Android 14, 8 GB RAM); hardware compatibility not verified. Test with original Joyride stopped and its Accessibility service disabled; restart Tometo if it still fails to bind. Do not change eligibility or bypass Android permission decisions.
- Added a regression test for a slow service rebind. Full Android build and device testing are still required.
