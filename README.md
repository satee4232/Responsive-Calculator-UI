# Responsive-Calculator-UI
This project is a React Native advanced calculator application built using functional components and React Hooks. It supports basic and advanced mathematical operations including addition, subtraction, multiplication, division, percentage, and parentheses. The UI is clean and responsive using Flexbox and dynamic sizing. 



import React, { useState } from "react";
import {
  View,
  Text,
  TouchableOpacity,
  StyleSheet,
  SafeAreaView,
  Dimensions,
} from "react-native";

const { width } = Dimensions.get("window");

// Main App Component
const App: React.FC = () => {
  // Stores user input expression
  const [input, setInput] = useState<string>("");

  // Stores calculated result
  const [result, setResult] = useState<string>("");

  // Function to handle button press
  const handlePress = (value: string): void => {
    setInput((prev) => prev + value);
  };

  // Clears both input and result
  const clearAll = (): void => {
    setInput("");
    setResult("");
  };

  // Deletes last character
  const deleteLast = (): void => {
    setInput((prev) => prev.slice(0, -1));
  };

  // Evaluates the mathematical expression
  const calculate = (): void => {
    try {
      let exp = input.replace(/×/g, "*").replace(/÷/g, "/");
      const evalResult = eval(exp);
      setResult(evalResult.toString());
    } catch {
      setResult("Error");
    }
  };

  // Button Component (Reusable)
  type ButtonProps = {
    title: string;
    onPress: () => void;
    style?: object;
  };

  const CalcButton: React.FC<ButtonProps> = ({ title, onPress, style }) => (
    <TouchableOpacity style={[styles.button, style]} onPress={onPress}>
      <Text style={styles.buttonText}>{title}</Text>
    </TouchableOpacity>
  );

  return (
    <SafeAreaView style={styles.container}>
      {/* Display Section */}
      <View style={styles.display}>
        <Text style={styles.inputText}>{input || "0"}</Text>
        <Text style={styles.resultText}>{result}</Text>
      </View>

      {/* Buttons Section */}
      <View style={styles.row}>
        <CalcButton title="C" onPress={clearAll} style={styles.operator} />
        <CalcButton title="DEL" onPress={deleteLast} style={styles.operator} />
        <CalcButton title="%" onPress={() => handlePress("%")} style={styles.operator} />
        <CalcButton title="÷" onPress={() => handlePress("÷")} style={styles.operator} />
      </View>

      <View style={styles.row}>
        <CalcButton title="7" onPress={() => handlePress("7")} />
        <CalcButton title="8" onPress={() => handlePress("8")} />
        <CalcButton title="9" onPress={() => handlePress("9")} />
        <CalcButton title="×" onPress={() => handlePress("×")} style={styles.operator} />
      </View>

      <View style={styles.row}>
        <CalcButton title="4" onPress={() => handlePress("4")} />
        <CalcButton title="5" onPress={() => handlePress("5")} />
        <CalcButton title="6" onPress={() => handlePress("6")} />
        <CalcButton title="-" onPress={() => handlePress("-")} style={styles.operator} />
      </View>

      <View style={styles.row}>
        <CalcButton title="1" onPress={() => handlePress("1")} />
        <CalcButton title="2" onPress={() => handlePress("2")} />
        <CalcButton title="3" onPress={() => handlePress("3")} />
        <CalcButton title="+" onPress={() => handlePress("+")} style={styles.operator} />
      </View>

      <View style={styles.row}>
        <CalcButton title="(" onPress={() => handlePress("(")} />
        <CalcButton title="0" onPress={() => handlePress("0")} />
        <CalcButton title=")" onPress={() => handlePress(")")} />
        <CalcButton title="=" onPress={calculate} style={styles.equal} />
      </View>
    </SafeAreaView>
  );
};

export default App;

// Styles (Responsive)
const styles = StyleSheet.create({
  container: {
    flex: 1,
    backgroundColor: "#0f172a",
    justifyContent: "flex-end",
  },
  display: {
    padding: 20,
    alignItems: "flex-end",
  },
  inputText: {
    fontSize: width * 0.07,
    color: "#94a3b8",
  },
  resultText: {
    fontSize: width * 0.1,
    color: "#fff",
    marginTop: 10,
  },
  row: {
    flexDirection: "row",
  },
  button: {
    flex: 1,
    padding: width * 0.05,
    margin: 5,
    backgroundColor: "#1e293b",
    alignItems: "center",
    borderRadius: 12,
  },
  buttonText: {
    fontSize: width * 0.06,
    color: "#fff",
  },
  operator: {
    backgroundColor: "#f97316",
  },
  equal: {
    backgroundColor: "#22c55e",
  },
});
