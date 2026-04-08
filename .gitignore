import 'package:flutter/material.dart';
import 'package:speech_to_text/speech_to_text.dart';
import 'package:flutter_tts/flutter_tts.dart';

void main() => runApp(AssistenteApp());

class AssistenteApp extends StatefulWidget {
  @override
  _AssistenteAppState createState() => _AssistenteAppState();
}

class _AssistenteAppState extends State<AssistenteApp> {
  SpeechToText _speech = SpeechToText();
  FlutterTts _tts = FlutterTts();
  bool _escutando = false;

  @override
  void initState() {
    super.initState();
    _tts.setLanguage("pt-BR");
  }

  void _escutar() async {
    await _speech.listen(onResult: (resultado) {
      if (resultado.finalResult) {
        _responder(resultado.recognizedWords);
      }
    });
    setState(() => _escutando = true);
  }

  void _responder(String comando) {
    String resposta;
    if (comando.contains('olá')) resposta = 'Olá! Como posso ajudar?';
    else if (comando.contains('hora')) resposta = 'São ${DateTime.now().hour}:${DateTime.now().minute}';
    else resposta = 'Entendi: $comando';
    
    _tts.speak(resposta);
  }

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      home: Scaffold(
        appBar: AppBar(title: Text('🤖 Assistente Android')),
        body: Center(
          child: Column(
            mainAxisAlignment: MainAxisAlignment.center,
            children: [
              Icon(_escutando ? Icons.mic : Icons.mic_none, size: 100, color: _escutando ? Colors.red : Colors.blue),
              Text(_escutando ? '🎤 OUVINDO...' : 'Toque o microfone', style: TextStyle(fontSize: 24)),
              ElevatedButton(
                onPressed: _escutar,
                child: Text('FALAR AGORA'),
                style: ElevatedButton.styleFrom(padding: EdgeInsets.all(20)),
              ),
            ],
          ),
        ),
      ),
    );
  }
}
