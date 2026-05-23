import streamlit as st
import matplotlib.pyplot as plt
import numpy as np

st.set_page_config(page_title="Simulasi Titrasi", layout="centered")

st.title("🧪 Simulasi Titrasi Asam-Basa")

# ================= INPUT =================
st.header("🔢 Input Data")

Ma = st.number_input("Konsentrasi Asam (M)", min_value=0.0, value=0.1)
Mb = st.number_input("Konsentrasi Basa (M)", min_value=0.0, value=0.1)
Va = st.number_input("Volume Asam (mL)", min_value=0.0, value=25.0)

# Hitung titik ekuivalen
if Mb != 0:
    Veq = (Ma * Va) / Mb
else:
    Veq = 0

st.write(f"📍 Titik ekuivalen ≈ **{Veq:.2f} mL**")

# ================= SIMULASI =================
st.header("⚗️ Simulasi")

if "Vb" not in st.session_state:
    st.session_state.Vb = 0
    st.session_state.dataX = []
    st.session_state.dataY = []

def hitung_pH(Vb):
    if Vb < Veq:
        return 3 + Vb * 0.1
    elif Vb == Veq:
        return 7
    else:
        return 7 + (Vb - Veq) * 0.2

col1, col2 = st.columns(2)

with col1:
    if st.button("💧 Teteskan"):
        st.session_state.Vb += 1
        pH = hitung_pH(st.session_state.Vb)

        st.session_state.dataX.append(st.session_state.Vb)
        st.session_state.dataY.append(pH)

    if st.button("🔄 Reset"):
        st.session_state.Vb = 0
        st.session_state.dataX = []
        st.session_state.dataY = []

# ================= OUTPUT =================
Vb = st.session_state.Vb

if Vb != 0:
    pH = hitung_pH(Vb)
else:
    pH = 0

st.subheader("📊 Hasil")
st.write(f"Volume Basa: **{Vb} mL**")
st.write(f"pH: **{pH:.2f}**")

if Vb < Veq:
    st.info("Asam dominan")
elif Vb == Veq:
    st.success("Titik ekuivalen tercapai!")
else:
    st.warning("Basa berlebih (over titrasi)")

# ================= GRAFIK =================
st.subheader("📈 Kurva Titrasi")

if len(st.session_state.dataX) > 0:
    fig, ax = plt.subplots()
    ax.plot(st.session_state.dataX, st.session_state.dataY)
    ax.set_xlabel("Volume Basa (mL)")
    ax.set_ylabel("pH")
    ax.set_title("Kurva Titrasi")

    st.pyplot(fig)
else:
    st.write("Belum ada data grafik")
