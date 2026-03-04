# Codigo_main_dart
import 'package:flutter/material.dart';

void main() {
  runApp(MyApp());
}

class MyApp extends StatelessWidget {
  final String myName = "Ana";
  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      title: 'Hello Name App',
      home: Scaffold(
        appBar: AppBar(
          title: Text('Hello App'),
        ),
        body: Center(
          child: Text(
            'Hi! my name is $myName',
            style: TextStyle(fontSize: 24),
          ),
        ),
      ),
    );
  }
}
