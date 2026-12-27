import 'dart:convert';
import 'dart:async';
import 'package:flutter/material.dart';
import 'package:shared_preferences/shared_preferences.dart';

void main() => runApp(const KiswahiliApp());

const purple=Color(0xff673ab7), blue=Color(0xff2196f3), yellow=Color(0xffffc107);

class KiswahiliApp extends StatelessWidget {
 const KiswahiliApp({super.key});

 @override Widget build(BuildContext context)=>MaterialApp(
 title:'Kiswahili with Sir Hamed',
 debugShowCheckedModeBanner:false,
 theme:ThemeData(colorScheme:ColorScheme.fromSeed(seedColor:purple),useMaterial3:true),
 home:const Dashboard());
}

class Dashboard extends StatefulWidget {
 const Dashboard({super.key});

 @override State<Dashboard> createState()=>DashboardState();
}

class DashboardState extends State<Dashboard>{
 int tab=0;
 String role='Student', name='Student', email='', admission='', graduation='', payment='Welcome';

 final lessons=<String>[
 'Greetings',
 'Numbers',
 'Family',
 'Everyday conversations',
 'Food and shopping',
 'Travel and directions'
 ];

 final done=<String>{};
 final results=<int>[];
 final students=<String>[];
 final payments=<String>[];

 final questions=<Map<String,Object>>[
 {'q':'How do you say Hello?','a':['Habari','Asante','Kwaheri'],'c':0},
 {'q':'What does Asante mean?','a':['Goodbye','Thank you','Welcome'],'c':1},
 {'q':'How do you say one?','a':['Mbili','Tatu','Moja'],'c':2},
 {'q':'What does Karibu mean?','a':['Welcome','Goodbye','Thank you'],'c':0}
 ];

 @override void initState(){
 super.initState();
 load();
 }

 Future<void> load() async {
 final p=await SharedPreferences.getInstance();
 final s=p.getString('v25');
 if(s==null)return;

 final m=jsonDecode(s);
 if(!mounted)return;

 setState((){
 name=m['name']??name;
 email=m['email']??'';
 admission=m['admission']??'';
 graduation=m['graduation']??'';
 payment=m['payment']??payment;
 role=m['role']??role;
 done.addAll((m['done'] as List).cast<String>());
 results.addAll((m['results'] as List).cast<int>());
 students.addAll((m['students'] as List).cast<String>());
 payments.addAll((m['payments'] as List).cast<String>());
 });
 }

 Future<void> save() async {
 final p=await SharedPreferences.getInstance();

 await p.setString('v25',jsonEncode({
 'name':name,
 'email':email,
 'admission':admission,
 'graduation':graduation,
 'payment':payment,
 'role':role,
 'done':done.toList(),
 'results':results,
 'students':students,
 'payments':payments
 }));
 }

 Future<void> date(bool isAdmission) async {
 final d=await showDatePicker(
 context:context,
 firstDate:DateTime(2020),
 lastDate:DateTime(2100),
 initialDate:DateTime.now()
 );

 if(d!=null){
 setState((){
 if(isAdmission){
 admission=d.toIso8601String().substring(0,10);
 }else{
 graduation=d.toIso8601String().substring(0,10);
 }
 });
 await save();
 }
 }

 void message(String title,String body)=>showDialog(
 context:context,
 builder:(c)=>AlertDialog(
 title:Text(title),
 content:Text(body),
 actions:[
 TextButton(
 onPressed:()=>Navigator.pop(c),
 child:const Text('Great!')
 )
 ]
 )
 );

 @override Widget build(BuildContext context){

 final pages=<Widget>[

 ListView(children:[
 Container(
 padding:const EdgeInsets.all(20),
 decoration:BoxDecoration(
 gradient:const LinearGradient(colors:[purple,blue]),
 borderRadius:BorderRadius.circular(18)
 ),
 child:Column(
 crossAxisAlignment:CrossAxisAlignment.start,
 children:[
 Text('Karibu, $name!',
 style:const TextStyle(fontSize:26,color:Colors.white,fontWeight:FontWeight.bold)),
 const Text('Learn Kiswahili with confidence',style:TextStyle(color:Colors.white)),
 Text('Lessons completed: ${done.length}/${lessons.length}',style:const TextStyle(color:Colors.white))
 ]
 )
 ),
 const SizedBox(height:12),

 ...lessons.map((l)=>Card(
 child:ListTile(
 title:Text(l),
 trailing:done.contains(l)?const Icon(Icons.check_circle):const Icon(Icons.arrow_forward),
 onTap:()=>lesson(l)
 )
 ))
 ]),

 ListView(children:[
 FilledButton(
 onPressed:()=>quiz(false),
 child:const Text('Start practice quiz')
 ),
 FilledButton.tonal(
 onPressed:()=>quiz(true),
 child:const Text('Start timed examination')
 ),
 const ListTile(title:Text('Results and progress')),

 ...results.map((s)=>ListTile(
 leading:const Icon(Icons.emoji_events,color:yellow),
 title:Text('Score: $s/${questions.length}'),
 subtitle:Text(s>=3?'Excellent progress!':'Keep practising!')
 )),

 const ListTile(
 title:Text('Class rankings'),
 subtitle:Text('Your class rankings appear as class results are recorded.')
 )
 ]),

 ListView(children:[
 const Text('Student profile',style:TextStyle(fontSize:22)),

 TextFormField(
 initialValue:name,
 decoration:const InputDecoration(labelText:'Full name'),
 onChanged:(v)=>name=v
 ),

 TextFormField(
 initialValue:email,
 decoration:const InputDecoration(labelText:'Email'),
 onChanged:(v)=>email=v
 ),

 ListTile(
 title:const Text('Admission date'),
 subtitle:Text(admission),
 onTap:()=>date(true)
 ),

 ListTile(
 title:const Text('Graduation date'),
 subtitle:Text(graduation),
 onTap:()=>date(false)
 ),

 TextFormField(
 decoration:const InputDecoration(labelText:'M-PESA transaction code'),
 onFieldSubmitted:(v){
 if(v.trim().isEmpty)return;

 setState((){
 payment='Payment submitted: $v';
 payments.add('$name: $v');
 });

 save();
 message('Payment received','Your payment details have been recorded.');
 }
 ),

 ListTile(
 title:const Text('Payment progress'),
 subtitle:Text(payment)
 ),

 FilledButton(
 onPressed:()async{
 setState((){});
 await save();
 },
 child:const Text('Save profile')
 ),

 if(graduation.isNotEmpty)
 FilledButton.tonal(
 onPressed:()=>message(
 'Certificate of completion',
 'This certificate recognises $name for completing Kiswahili studies. Graduation date: $graduation'
 ),
 child:const Text('View certificate')
 )
 ]),

 ListView(children:[
 const Text('Learning management',style:TextStyle(fontSize:22)),

 TextFormField(
 decoration:const InputDecoration(labelText:'Student name'),
 onFieldSubmitted:(v){
 if(v.trim().isEmpty)return;
 setState(()=>students.add(v));
 save();
 }
 ),

 ...students.map((s)=>ListTile(title:Text(s))),

 TextFormField(
 decoration:const InputDecoration(labelText:'New lesson'),
 onFieldSubmitted:(v){
 if(v.trim().isEmpty)return;
 setState(()=>lessons.add(v));
 }
 ),

 const ListTile(title:Text('Payment records')),
 ...payments.map((s)=>ListTile(title:Text(s))),

 const ListTile(
 title:Text('Administration'),
 subtitle:Text('Students, lessons and payment records on this device')
 )
 ])

 ];
