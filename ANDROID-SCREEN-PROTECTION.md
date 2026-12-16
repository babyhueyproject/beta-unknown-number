# Android screenshot protection (next integration step)

The GitHub Pages web build cannot reliably block OS screenshots or screen recording. The current web layer only disables ordinary image dragging and context-menu access where supported; it is not screenshot protection.

For actual Android protection, wrap this web app in a native Android WebView and enable `FLAG_SECURE` on the Activity that displays the protected game screens:

```kotlin
import android.os.Bundle
import android.view.WindowManager
import android.webkit.WebView
import androidx.appcompat.app.AppCompatActivity

class GameActivity : AppCompatActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        window.setFlags(
            WindowManager.LayoutParams.FLAG_SECURE,
            WindowManager.LayoutParams.FLAG_SECURE
        )
        val webView = WebView(this)
        webView.settings.javaScriptEnabled = true
        webView.settings.domStorageEnabled = true
        webView.loadUrl("https://babyhueyproject.github.io/unknown-number/")
        setContentView(webView)
    }
}
```

`FLAG_SECURE` blocks screenshots and screen recording for the Activity on supported Android devices. This file is an implementation note only; no native Android APK is included in this web ZIP.
