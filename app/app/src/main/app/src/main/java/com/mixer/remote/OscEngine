package com.mixer.remote

import kotlinx.coroutines.CoroutineScope
import kotlinx.coroutines.Dispatchers
import kotlinx.coroutines.Job
import kotlinx.coroutines.delay
import kotlinx.coroutines.isActive
import kotlinx.coroutines.launch
import java.net.DatagramPacket
import java.net.DatagramSocket
import java.net.InetAddress
import java.nio.ByteBuffer
import java.nio.ByteOrder

class OscEngine {
    private var socket: DatagramSocket? = null
    private var mixerIp: InetAddress? = null
    private val port = 10023
    private var keepAliveJob: Job? = null
    private val scope = CoroutineScope(Dispatchers.IO)

    fun connect(ipString: String, onStatusChange: (Boolean) -> Unit) {
        scope.launch {
            try {
                disconnect()
                mixerIp = InetAddress.getByName(ipString.trim())
                socket = DatagramSocket()
                onStatusChange(true)

                keepAliveJob = scope.launch {
                    while (isActive) {
                        sendOsc("/xremote")
                        delay(5000)
                    }
                }
            } catch (e: Exception) {
                e.printStackTrace()
                onStatusChange(false)
            }
        }
    }

    fun disconnect() {
        keepAliveJob?.cancel()
        socket?.close()
        socket = null
    }

    fun setFader(channel: Int, value: Float) {
        val chStr = String.format("%02d", channel)
        sendOscFloat("/ch/$chStr/mix/fader", value.coerceIn(0f, 1f))
    }

    fun setMute(channel: Int, isMuted: Boolean) {
        val chStr = String.format("%02d", channel)
        val state = if (isMuted) 0 else 1
        sendOscInt("/ch/$chStr/mix/on", state)
    }

    private fun sendOsc(address: String) {
        scope.launch {
            try {
                val ip = mixerIp ?: return@launch
                val addrBytes = padString(address)
                val packet = DatagramPacket(addrBytes, addrBytes.size, ip, port)
                socket?.send(packet)
            } catch (e: Exception) {
                e.printStackTrace()
            }
        }
    }

    private fun sendOscFloat(address: String, value: Float) {
        scope.launch {
            try {
                val ip = mixerIp ?: return@launch
                val addrBytes = padString(address)
                val tagBytes = padString(",f")
                val valBytes = ByteBuffer.allocate(4).order(ByteOrder.BIG_ENDIAN).putFloat(value).array()
                val data = addrBytes + tagBytes + valBytes
                val packet = DatagramPacket(data, data.size, ip, port)
                socket?.send(packet)
            } catch (e: Exception) {
                e.printStackTrace()
            }
        }
    }

    private fun sendOscInt(address: String, value: Int) {
        scope.launch {
            try {
                val ip = mixerIp ?: return@launch
                val addrBytes = padString(address)
                val tagBytes = padString(",i")
                val valBytes = ByteBuffer.allocate(4).order(ByteOrder.BIG_ENDIAN).putInt(value).array()
                val data = addrBytes + tagBytes + valBytes
                val packet = DatagramPacket(data, data.size, ip, port)
                socket?.send(packet)
            } catch (e: Exception) {
                e.printStackTrace()
            }
        }
    }

    private fun padString(str: String): ByteArray {
        val bytes = str.toByteArray(Charsets.UTF_8)
        val padLen = 4 - (bytes.size % 4)
        return bytes + ByteArray(padLen) { 0 }
    }
}
