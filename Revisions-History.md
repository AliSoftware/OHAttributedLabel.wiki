This page tries to sum up the major changes that appeared across the various `OHAttributedLabel` versions/tags

----

# Version 2.1.0 — UIAppearance support and optimizations

* Adds `UIAppearance` support for iOS5, to let you easily customize the link color and style of all of your `OHAttributedLabel` instances for your whole app, to fit your application design.
* Optimize the calls to `recomputeLinksInText`, to prevent the computation to be done multiple times (i.e. each time we change one of the properties) per RunLoop and enforce it to be done only once per RunLoop iteration. (Meaning it now uses the pattern similar to the `setNeedsDisplay` methods, only setting a flag to trigger the computation only once when needed).

_This last optimization should reduce the time used especially when you change multiple properties in a row._

# Version 2.0.0 — Change in delegate API

* Changed the name of the delegate method from `colorForLink:underlineStyle:` to `attributedLabel:colorForLink:underlineStyle:`.

This is the only change since 1.3.1 but it had to be done to better fit the naming conventions, and is needed if you want to return the default link color and underline style from your delegate methods depending on some conditions.

Besides, as it changes the delegate API, and this version as been retested for various bugs and considered stable enough, it was time to increase to the enxt major version.

> ### Important Note ###
> If you update from a previous version, be sure to update your code to **change the method signature in your delegate implementation** to the new one! _(As the previous delegate method signature will stop being called in this new version, the new one being used instead)_

# Version 1.3.1 — Optimizations

* Optimizations for links computation, by avoiding to allocate an `NSDataDetector` at each computation of the links (but allocating it once, when `automaticallyAddLinksForTypes` changes).

_This trick may be simple but **increase performance a lot compared to 1.3.0 especially when `OHAttributedLabel` is used in a `UITableViewCell`**, as links are recomputed each time a cell is reused and its `attributedText` property is set to a new value._

# Version 1.3.0 — Optimizations

* Various drawing optimizations, especially by now keeping the `NSAttributedString` with detected links in cache instead of recomputing the automatically detected links each time (at each redraw).
* Fix regressions introduced in 1.2.0 (especially on `highlightedLinkColor` and some text color issues)
* Adds the `NSTextCheckingResult` addition to retrieve preformatted `NSURL` for Google or Apple Maps app.

# Version 1.2.0 — ARC support, iOS6 compatibility

* **ARC support**
* The class has been tested with the **iOS6 Beta SDK**
* Depreciation of fake constant `UITextAlignmentJustify` because it now throws an exception in iOS6. Use `setTextAlignment:lineBreakMode:` on your `NSAttributedString` instead now.
* Added warnings for known issues (for properties not supported by CoreText)
* Accessibility label now updated when text is updated
* some performance (`customLinks` allocation deferred, `attributedTextWithLinks` not copied anymore -- note that this introduced a regression that was fixed in 1.3.0 -- and `respondsToSelector:` check cached)

# Version 1.1.1 — Fix Leaks

* Fixed Apple leak (adding an attribute on an `NSAttributedString` does not release the previous affected attribute) and removed some warnings about undeclared private methods.

# Version 1.1.0 — Link detection for any type

* Generalized automatic link detection to any `NSTextCheckingType` allowing links of any kind to be detected automatically.
* Added `setTextIsBold:range:` method to change the font variant easily, even across `CTRuns` that use different fonts.
* Tried to add subscript/superscript support in `NSAttributedString+Attributes`, but aborted since quite no CoreText font support it in practice.

# Version 1.0.0 — First stable release. Optimizations + Xcode4/LLVM compatibility

* Optimized CTFrame computation, fixed leaks, fixed link touch detection when `centerVertically=YES` and various other bug fixes.
* Also fixed Clang-LLVM and Xcode4 warnings (version before 0.0.4 was developed with GCC & Xcode3)
* First version considered stable and trustworthy for production

# Version 0.3.0 — Bug Fixes

* Bug fixes & merge of various pull requests.
* Especially adding link color and underline style properties, fixed sizeThatFits and various links touches detection, and added `initWithFrame:` (before 0.0.3 only `initWithCoder:` was implemented)

# Version 0.2.0 — Links

* Added links autodetection

# Version 0.1.0 — First basic version

* First and basic pre-release version