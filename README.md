import React, { useState } from "react";
import { View, Text, TouchableOpacity, TextInput, StyleSheet } from "react-native";

export default function App() {
  const [screen, setScreen] = useState("splash");
  const [mood, setMood] = useState(null);
  const [journal, setJournal] = useState("");

  const moods = ["😢", "😕", "😐", "🙂", "😄"];

  const novaState = () => {
    if (!mood) return "🥚 Egg";
    if (mood === "😢" || mood === "😕") return "🌑 Nova (resting)";
    if (mood === "😐") return "✨ Nova (growing)";
    return "🌌 Nova (evolved)";
  };

  if (screen === "splash") {
    return (
      <View style={styles.center}>
        <Text style={styles.title}>🌌 Nova Journey</Text>
        <TouchableOpacity onPress={() => setScreen("welcome")}>
          <Text style={styles.button}>Start</Text>
        </TouchableOpacity>
      </View>
    );
  }

  if (screen === "welcome") {
    return (
      <View style={styles.center}>
        <Text style={styles.subtitle}>Begin Your Journey 🌱</Text>

        <TouchableOpacity onPress={() => setScreen("mood")}>
          <Text style={styles.button}>Begin</Text>
        </TouchableOpacity>

        <TouchableOpacity onPress={() => setScreen("home")}>
          <Text style={styles.buttonSecondary}>Continue</Text>
        </TouchableOpacity>
      </View>
    );
  }

  if (screen === "mood") {
    return (
      <View style={styles.center}>
        <Text style={styles.subtitle}>How are you feeling? 💭</Text>

        <View style={{ flexDirection: "row" }}>
          {moods.map((m) => (
            <TouchableOpacity key={m} onPress={() => setMood(m)}>
              <Text style={styles.emoji}>{m}</Text>
            </TouchableOpacity>
          ))}
        </View>

        <TouchableOpacity onPress={() => setScreen("home")}>
          <Text style={styles.button}>Enter Nova</Text>
        </TouchableOpacity>
      </View>
    );
  }

  if (screen === "home") {
    return (
      <View style={styles.center}>
        <Text style={styles.big}>{novaState()}</Text>

        <Text style={styles.text}>Mood: {mood || "Not set"}</Text>

        <TouchableOpacity onPress={() => setScreen("journal")}>
          <Text style={styles.button}>Journal 📓</Text>
        </TouchableOpacity>

        <TouchableOpacity onPress={() => setScreen("mood")}>
          <Text style={styles.buttonSecondary}>Update Mood</Text>
        </TouchableOpacity>
      </View>
    );
  }

  if (screen === "journal") {
    return (
      <View style={styles.container}>
        <Text style={styles.subtitle}>Journal 📓</Text>

        <TextInput
          style={styles.input}
          placeholder="Write your thoughts..."
          value={journal}
          onChangeText={setJournal}
          multiline
        />

        <TouchableOpacity onPress={() => setScreen("home")}>
          <Text style={styles.button}>Save</Text>
        </TouchableOpacity>
      </View>
    );
  }

  return null;
}

const styles = StyleSheet.create({
  center: {
    flex: 1,
    justifyContent: "center",
    alignItems: "center",
    backgroundColor: "#000"
  },
  container: {
    flex: 1,
    padding: 20,
    backgroundColor: "#000",
    justifyContent: "center"
  },
  title: {
    fontSize: 30,
    color: "white",
    marginBottom: 20
  },
  subtitle: {
    fontSize: 18,
    color: "white",
    marginBottom: 20
  },
  text: {
    color: "white",
    marginBottom: 20
  },
  big: {
    fontSize: 50,
    color: "white",
    marginBottom: 10
  },
  button: {
    backgroundColor: "#6b21a8",
    color: "white",
    padding: 10,
    margin: 5,
    borderRadius: 10
  },
  buttonSecondary: {
    backgroundColor: "#444",
    color: "white",
    padding: 10,
    margin: 5,
    borderRadius: 10
  },
  emoji: {
    fontSize: 35,
    margin: 5
  },
  input: {
    backgroundColor: "white",
    padding: 10,
    borderRadius: 10,
    height: 150,
    marginBottom: 20
  }
});
