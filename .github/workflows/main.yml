
package com.nexora.game

import android.app.Activity
import android.os.Bundle
import android.graphics.Color
import android.graphics.Typeface
import android.view.Gravity
import android.view.ViewGroup
import android.widget.*

class MainActivity : Activity() {

    private val bg = Color.rgb(12, 18, 35)
    private val card = Color.rgb(25, 35, 59)
    private val blue = Color.rgb(65, 125, 255)

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        showLogin()
    }

    private fun showLogin() {
        val layout = LinearLayout(this).apply {
            orientation = LinearLayout.VERTICAL
            gravity = Gravity.CENTER
            setPadding(25, 30, 25, 30)
            setBackgroundColor(bg)
        }

        val title = TextView(this).apply {
            text = "NEXORA 52"
            textSize = 30f
            gravity = Gravity.CENTER
            setTextColor(Color.WHITE)
            typeface = Typeface.DEFAULT_BOLD
        }
        layout.addView(title)

        val subtitle = TextView(this).apply {
            text = "VERSION 10.0"
            textSize = 14f
            gravity = Gravity.CENTER
            setTextColor(Color.LTGRAY)
        }
        layout.addView(subtitle)

        val name = EditText(this).apply {
            hint = "Enter Player Name"
            setSingleLine(true)
            setTextColor(Color.WHITE)
            setHintTextColor(Color.LTGRAY)
            setPadding(15, 12, 15, 12)
            setBackgroundColor(card)
        }

        val params = LinearLayout.LayoutParams(
            ViewGroup.LayoutParams.MATCH_PARENT,
            ViewGroup.LayoutParams.WRAP_CONTENT
        )
        params.topMargin = 35
        layout.addView(name, params)

        val button = Button(this).apply {
            text = "CREATE PLAYER"
            isAllCaps = false
            setTextColor(Color.WHITE)
            setBackgroundColor(blue)
        }

        layout.addView(button, params)

        button.setOnClickListener {
            val playerName = name.text.toString().trim()

            if (playerName.length < 3) {
                name.error = "Enter at least 3 characters"
            } else {
                showProfile(playerName)
            }
        }

        setContentView(layout)
    }

    private fun showProfile(playerName: String) {
        val layout = LinearLayout(this).apply {
            orientation = LinearLayout.VERTICAL
            gravity = Gravity.CENTER
            setPadding(25, 30, 25, 30)
            setBackgroundColor(bg)
        }

        val profile = TextView(this).apply {
            text = "PLAYER PROFILE"
            textSize = 26f
            gravity = Gravity.CENTER
            setTextColor(Color.WHITE)
            typeface = Typeface.DEFAULT_BOLD
        }
        layout.addView(profile)

        val details = TextView(this).apply {
            text = """
                Welcome, $playerName!

                Player Level: 1
                Coins: 0
                Tokens: 0
                Status: New Player
            """.trimIndent()
            textSize = 19f
            setTextColor(Color.WHITE)
            gravity = Gravity.CENTER
            setPadding(10, 30, 10, 30)
        }
        layout.addView(details)

        val lobby = Button(this).apply {
            text = "OPEN GAME LOBBY"
            isAllCaps = false
            setOnClickListener {
                Toast.makeText(
                    this@MainActivity,
                    "Online multiplayer is coming soon!",
                    Toast.LENGTH_LONG
                ).show()
            }
        }
        layout.addView(lobby)

        setContentView(layout)
    }
}
