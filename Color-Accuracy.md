Same View rendered on different machines might produce slightly different PNG images:

|         name        |    expected    |    actual    |  difference  | max color difference |
| ------------------- |:--------------:|:------------:|:------------:|:-------------------- |
| [FavoriteView.1][1] | ![expected 1]  |   ![actual1] |  ![diff 1]   | 3.125 %              |
| [FavoriteView.2][2] | ![expected 2]  |   ![actual2] |  ![diff 2]   | 4.6875 %             |

This often cause snapshots tests to fail when comparing image files.

By using color accuracy we can ignore small difference and use same expected image on different machines.

### Simulator Graphics Card

Even when rendering images on iOS Simulator using CPU, Simulator is using GPU of the Mac to render views to images.

This cause small differences, like in above example Intel Mac produce 1.15% color difference from Apple Silicon Mac.

The same view rendered on a Virtual Mac produce up to 5% difference.


[1]: https://github.com/paulz/SwiftUI-snapshot-testing/blob/a0bb767ea28394e4d092fce7da6d2fc4f01046ba/Example/App/FavoriteView.swift#L30-L30
[2]: https://github.com/paulz/SwiftUI-snapshot-testing/blob/a0bb767ea28394e4d092fce7da6d2fc4f01046ba/Example/App/FavoriteView.swift#L31-L32
[expected 1]: https://github.com/paulz/SwiftUI-snapshot-testing/blob/a0bb767ea28394e4d092fce7da6d2fc4f01046ba/Example/ApplicationTests/Snapshots/FavoriteView.1.png?raw=true
[expected 2]: https://github.com/paulz/SwiftUI-snapshot-testing/blob/a0bb767ea28394e4d092fce7da6d2fc4f01046ba/Example/ApplicationTests/Snapshots/FavoriteView.2.png?raw=true
[actual2]: https://user-images.githubusercontent.com/59230/175867510-9e09e07c-8cfc-484f-a005-da7f85161d57.png
[actual1]: https://user-images.githubusercontent.com/59230/175867511-228e46c8-a8f6-4d24-a2bf-eb693a6535c7.png
[diff 2]: https://user-images.githubusercontent.com/59230/175867512-346ea61f-64af-415e-9cfb-cbfd50a1de15.png
[diff 1]: https://user-images.githubusercontent.com/59230/175867513-133482fc-093c-4cd1-91fb-bb24a5372618.png
