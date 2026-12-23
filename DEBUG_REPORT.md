# Week 3 — Flutter UI Debug Report

**Student ID:** 116710905117-3  
**Repository URL:** https://github.com/kanna1150/flutter-week3-debugging-116710905117-3  
**AI assistance used?**Yes Used Gemini to review my property changes against the checklist and tested all four screens on Chrome to verify the layout.

> Save this file as `DEBUG_REPORT.md` in your public repository.

## Challenge 1 — Profile
**Visible problem(s):** Bright yellow background, tiny avatar, mismatched text sizes/colors, right-aligned cramped layout, unstyled About Me section, and clashing button colors.  
**Widget/property changed:** Changed `Scaffold.backgroundColor` to `Colors.grey.shade100`; centered `AppBar` title with white text; updated outer `Padding` to `20` and `Column.crossAxisAlignment` to `center`; increased `CircleAvatar.radius` to `40` (`Colors.indigo`); fixed `TextStyle` sizes/weights and `SizedBox` gaps; wrapped About Me in a rounded `Container` (`padding: 16`); styled `ElevatedButton` in indigo/white.  
**Reason the fix works:** Consistent indigo-on-light-grey theme, balanced spacing, and proper font hierarchy make the profile screen readable and visually clean.  
**Before screenshot:** `screenshots/Challenge1(before).png`  
**After screenshot:** `screenshots/Challenge1(after).png`

## Challenge 2 — Courses
**Visible problem(s):** Loose unboxed course items, mismatched red calculator icon, tiny right-aligned heading, uneven spacing, and low-contrast lime button.  
**Widget/property changed:** Set outer `Padding` to `20`; aligned heading left with `22px` bold `TextStyle`; wrapped each course `Column` in `Expanded` and a rounded `Container` (`borderRadius: 12`, `padding: 12`, `Colors.indigo.shade50`); changed `Icons.calculate` color to `Colors.indigo`; updated total text and `ElevatedButton` colors.  
**Reason the fix works:** Equal-width `Expanded` cards with uniform styling and icon colors group related course data clearly and prevent width overflow.  
**Before screenshot:** `screenshots/Challenge2(before).png`  
**After screenshot:** `screenshots/challenge2(after).png`

## Challenge 3 — Schedule
**Visible problem(s):** Harsh yellow/pink row backgrounds, mismatched clock icon colors, cramped padding, and long course titles overflowing horizontally on narrow screens.  
**Widget/property changed:** Increased outer `Padding` to `20`; styled heading at `22px` bold; replaced flat colored boxes with matching rounded `Container` cards (`Colors.indigo.shade50`, `padding: 14`); standardized `Icons.schedule` to `Colors.indigo` (`size: 22`); wrapped long course `Text` widgets with `Expanded`, `maxLines: 2`, and `TextOverflow.ellipsis`; restyled Tuesday text to grey `14px`.  
**Reason the fix works:** `Expanded` constrains the text width inside the `Row` so long titles wrap or truncate cleanly without overflow on a 390px mobile screen.  
**Before screenshot:** `screenshots/Challenge3(before).png`  
**After screenshot:** `screenshots/Challenge3(after).png`  
**Narrow-screen evidence:** `screenshots/Challenge3(after).png`

## Challenge 4 — Dashboard
**Visible problem(s):** Green background, tiny unaligned headers, unboxed service icons with one mismatched red icon, harsh orange announcement box, and clashing yellow/red buttons.  
**Widget/property changed:** Changed `Scaffold.backgroundColor` to `Colors.grey.shade100`; centered `AppBar` title; updated outer `Padding` to `20` and welcome text to `22px` bold; wrapped all four service items in `Expanded` rounded `Container` cards with `30px` `Colors.indigo` icons; restyled the announcement `Container` and both `ElevatedButton` widgets to match the indigo theme.  
**Reason the fix works:** Grouping services into equal cards and unifying the color palette improves contrast, visual hierarchy, and layout balance.  
**Before screenshot:** `screenshots/Challenge4(before).png`  
**After screenshot:** `screenshots/Challenge4(after).png`

## Reflection
1. Which error was hardest to recognize and why?  
The text overflow in Challenge 3 because it looks fine on a wide desktop browser window and only breaks when resized to mobile width (390px).
2. What did you learn about Row, Column, and Container?  
`Row` and `Column` control alignment and axis flow, `Expanded` prevents horizontal text overflow inside a `Row`, and `Container` with `BoxDecoration` provides clean card structure and padding.
3. What would you improve if you had another 30 minutes?  
Extract repeated card widgets into reusable helper methods or custom `StatelessWidget` components to reduce duplicate styling code.
