C++の例外処理(unwind-dwarf2)  
[Exeption Handling Tableの英語文献](http://mentorembedded.github.io/cxx-abi/exceptions.pdf)  
[Itanium C++ ABI](http://mentorembedded.github.io/cxx-abi/abi-eh.html)  
[execptionの日本語解説](https://www.jinmei.org/blog/2009/06/18/1602)  
[Dwarf WIKI](http://wiki.dwarfstd.org/index.php?title=Exception_Handling)  
[dwarfの日本語文献](http://osdn.jp/projects/drdeamon64/wiki/DWARFファイルフォーマット)  
[dwarfの英語ブログ文献](http://ucla.jamesyxu.com/?p=231)  
[exceptionについて書いた英語論文](https://www.usenix.org/legacy/event/woot11/tech/final_files/Oakley.pdf)  
[gccのリファレンス．図つき](http://fossies.org/dox/glibc-2.21)  
[GCC実装について英語ブログ](http://www.airs.com/blog/archives/460)  
[DWARFの公式](http://dwarfstd.org/)  
[intel x64 conventions](http://www-users.cs.umn.edu/~chenh/Intel_software_convention_and_runtime_architecture_guide.pdf)  
[Itanium conventions](http://www.intel.com/content/dam/www/public/us/en/documents/guides/itanium-software-runtime-architecture-guide.pdf)  
[DWARFについて英語スライド](http://www.slideshare.net/hackitoergosum/hes2011-james-oakley-and-sergey-bratusexploitingthehardworkingdwarf)  
[DWARF公式ドキュメント](http://dwarfstd.org/doc/dwarf-2.0.0.pdf)  
[.eh_frameとかのセクションについて](http://refspecs.linuxfoundation.org/LSB_3.0.0/LSB-Core-generic/LSB-Core-generic/ehframechpt.html)  
[Exception Handling in IA64(WIESS Paper)](https://www.usenix.org/legacy/publications/library/proceedings/osdi2000/wiess2000/full_papers/dinechin/dinechin_html/index.html)  
[例外処理の簡単な説明？](http://www.systemcall.eu/blog/2010/10/zero-cost-exception-handling-in-cpp/)  
[わかりやすそうなC++例外処理をまとめたところ](http://www.deadp0rk.com/2013/10/03/c-exception-handling-stack-frame-destruction/)  
[わかりやすそうなC++例外処理をまとめたところ2](http://www.deadp0rk.com/2013/09/22/base_abi/)  
[http://www.hexblog.com/wp-content/uploads/2012/06/Recon-2012-Skochinsky-Compiler-Internals.pdf](http://www.hexblog.com/wp-content/uploads/2012/06/Recon-2012-Skochinsky-Compiler-Internals.pdf)  
## ダンプ方法
dwarfの.eh_frameをダンプしたいなら，
```
readelf -wf filename > filename.log
```
.gcc_except_tableを直接ダンプはできなさそうなので，アセンブリにコメントをつけることでダンプする．
```
gcc -S -dA filename -o filename.s
```
`-S`は前処理＆コンパイル処理までして，アセンブリ処理はしないよってオプション．`-dA`はdがデバッグ情報のダンプを示していて，続く文字列で具体的なダンプ内容を指定する．Aを指定するとアセンブリにコメントをつけることができる．  
###ファイルパス
```
host-gcc-final-4.8.3/libgcc/unwind.inc    #_Unwind_RaiseException
libgcc/unwind-dw2.c    #uw_install_context
```
##アンワインド処理
例外がthrowされると，スタックを巻き戻るが，どのスタックフレームでcatchするかを知るためにpersonalityというサブルーチンをつかう．  
フェーズ1：_UA_SEARCH_PHASEフラグをオンにして，personalityを繰り返し呼び出す  
フェーズ2：ハンドラが見つからなかったら，terminate()を実行するが，見つかったら，cleanupフェーズへ移行する（デストラクタによる後処理）．再度，personalityを今度は_UA_CLEANUP_PHASEフラグをオンにして繰り返し呼び出す．ハンドラのあるフレームが見つかったら，レジスタの状態を復帰して，landing padへ制御を移す．  
##personality
_UA_SEARCH_PHASE:現在のフレームがハンドラを持つかチェックし，持つなら_URC_HANDLER_FOUNDを返す　　
_UA_CLEANUP_PHASE：クリーンアップ処理を行う．IPを含むレジスタ郡をlanding padに制御を移すためにセットする．そして， _URC_INSTALL_CONTEXTを返す．  
_Unwind_GetLanguageSpecificData(context)によって，LSDAを得る．  
Phase2でcontextのリターンアドレスをlanding padに書き換える．（_Unwind_SetIP(context,landing_pad)によって行う）  
restore_caught_exception関数で__cxa_exception型の例外オブジェクトを復帰する．lsdaやlanding_padの情報を得る．
LSDAを解釈して，例外ハンドラのマッチングする？
ソースコードはeh_personality.cc
## throwの処理
__cxa_allocate_exception関数で例外オブジェクトを生成し，__cxa_throw関数で例外を投げる．__cxa_throwはリターンしない．
##例外処理のフロー
throw文 -> __cxa_allocate_exception, __cxa_throw -> _Unwind_RaiseException ->uw_init_context, for( uw_frame_state_for, personality, uw_update_context) =>personality ->_Unwind_GetLanguageSpecificData(context), get_object_from_ue(ue_header)->_Unwind_RaiseException_Phase2->for(uw_frame_state_for, personality, uw_update_context) =>personality-> restore_caught_exception(ue_header,handler_switch_value,langage_specific_data, landing_pad), _Unwind_SetIP(context, landing_pad)->uw_install_context_1-> for(memcpy), _Unwind_GetGRPtr-> __builtin_frob_return_addr((TARGET)->ra), __builtin_eh_return(offset, handler) 

## frame_dummyについて
__register_frame_infoこれを呼ぶための引数をセットする．例外処理の際にアンワインドスタックフレームをセットするために必要．

##構造体
### __cxa_eh_globals
各スレッドはこのオブジェクトにアクセスできる（グローバルオブジェクト）．caughtExceptionsは現在のスレッドで投げて，キャッチされる例外のリストで，uncaughtExceptionsは投げて，まだキャッチされてない例外の数．
```
// Each thread in a C++ program has access to a __cxa_eh_globals object.
struct __cxa_eh_globals
{
  __cxa_exception *caughtExceptions;  //アクティブな例外のリスト
  unsigned int uncaughtExceptions;  //キャッチされていない例外数．
#ifdef __ARM_EABI_UNWINDER__
  __cxa_exception* propagatingExceptions;
#endif
};
```
<dl>
<dt>caughtExceptions</dt><dd>アクティブな例外のリスト．例外ヘッダのnextfieldメンバで次の例外を参照する</dd>
<dt>uncaughtExceptions</dt><dd>__cxa_throw時にインクリ，__cxa_begin_catch時にデクリメ．uncaught_exceptionsで使われる</dd>
</dl>
### __cxa_exception
例外オブジェクト．例外ヘッダーも含んでる．(_Unwind_Exception型)
personalityでlanguageSpecificDataとcatchTempを参照することで，lsdaとlanding_padの情報を得る．
これらのメンバはPhase1のときに，更新されていて，Phase2で実際に使う．
```
// A primary C++ exception object consists of a header, which is a wrapper
// around an unwind object header with additional C++ specific information,
// followed by the exception object itself.

struct __cxa_exception
{
  // Manage the exception object itself.
  std::type_info *exceptionType;
  void (_GLIBCXX_CDTOR_CALLABI *exceptionDestructor)(void *);

  // The C++ standard has entertaining rules wrt calling set_terminate
  // and set_unexpected in the middle of the exception cleanup process.
  std::unexpected_handler unexpectedHandler;
  std::terminate_handler terminateHandler;

  // The caught exception stack threads through here.
  __cxa_exception *nextException;

  // How many nested handlers have caught this exception.  A negated
  // value is a signal that this object has been rethrown.
  int handlerCount;

#ifdef __ARM_EABI_UNWINDER__
  // Stack of exceptions in cleanups.
  __cxa_exception* nextPropagatingException;

  // The nuber of active cleanup handlers for this exception.
  int propagationCount;
#else
  // Cache parsed handler data from the personality routine Phase 1
  // for Phase 2 and __cxa_call_unexpected.
  int handlerSwitchValue;
  const unsigned char *actionRecord;
  const unsigned char *languageSpecificData;
  _Unwind_Ptr catchTemp;
  void *adjustedPtr;
#endif

  // The generic exception header.  Must be last.
  _Unwind_Exception unwindHeader;
};
```
### __cxa_refcounted_exception
```
struct __cxa_refcounted_exception
{
   // Manage this header.
   _Atomic_word referenceCount;
   // __cxa_exception must be last, and no padding can be after it.
   __cxa_exception exc;
 };
```
### _Unwind_Exception
例外のヘッダ．__Unwind_RaiseExceptionに渡す引数の構造体．メンバはダブルワードになってる．
```
struct _Unwind_Exception
{
    _Unwind_Exception_Class exception_class; //personalityが例外の種類判別するため．上位4バイトでベンダー．下位4バイトで言語の種類
    _Unwind_Exception_Cleanup_Fn exception_cleanup; //JAVAの例外をC++でキャッチするみたいな場合とかに，例外オブジェクトを破棄するため
    _Unwind_Word private_1; //personalityはこれ使っちゃダメ．
    _Unwind_Word private_2;
}
```
### _Unwind_Context
アンワインドステートを示す．
DWARF2の情報を格納する構造体． _Unwind_RaiseException()内で，アンワインドの処理のループ処理で使われる．
DWARF2は仮想のレジスタを18個持つ．この中に，リターンアドレスを格納するレジスタ(reg[8]で参照）と，CFAのオフセット計算に用いる値（ヨクワカラン）を格納するレジスタ(reg[4(たしか）])がある．

```
/* This is the register and unwind state for a particular frame.  This
   provides the information necessary to unwind up past a frame and return
   to its caller.  */
struct _Unwind_Context
{
  _Unwind_Context_Reg_Val reg[DWARF_FRAME_REGISTERS+1];
  void *cfa;
  void *ra;
  void *lsda;
  struct dwarf_eh_bases bases;
  /* Signal frame context.  */
#define SIGNAL_FRAME_BIT ((~(_Unwind_Word) 0 >> 1) + 1)
  /* Context which has version/args_size/by_value fields.  */
#define EXTENDED_CONTEXT_BIT ((~(_Unwind_Word) 0 >> 2) + 1)
  _Unwind_Word flags;
  /* 0 for now, can be increased when further fields are added to
     struct _Unwind_Context.  */
  _Unwind_Word version;
  _Unwind_Word args_size;
  char by_value[DWARF_FRAME_REGISTERS+1];
};
```
<dl>
<dt></dt><dd></dd>
<dt></dt><dd></dd>
</dl>
### _Unwind_FrameState
呼び出し元のFDEを示す．
CIE(Common Information Entry)とFDE(Frame Description Entry)で決まるフレームの状態を格納する構造体．  
cfa_regメンバとretaddr_columnメンバがDWARF2の仮想レジスタのそれぞれのインデックスになっている．cfa_offsetメンバと仮想レジスタのcfaの値からCFAのアドレスを求める
```
/* The result of interpreting the frame unwind info for a frame.
   This is all symbolic at this point, as none of the values can
   be resolved until the target pc is located.  */
typedef struct
{
  /* Each register save state can be described in terms of a CFA slot,
     another register, or a location expression.  */
  struct frame_state_reg_info
  {
    struct {
      union {
	_Unwind_Word reg;
	_Unwind_Sword offset;
	const unsigned char *exp;
      } loc;
      enum {
	REG_UNSAVED,
	REG_SAVED_OFFSET,
	REG_SAVED_REG,
	REG_SAVED_EXP,
	REG_SAVED_VAL_OFFSET,
	REG_SAVED_VAL_EXP,
	REG_UNDEFINED
      } how;
    } reg[DWARF_FRAME_REGISTERS+1];

    /* Used to implement DW_CFA_remember_state.  */
    struct frame_state_reg_info *prev;

    /* The CFA can be described in terms of a reg+offset or a
       location expression.  */
    _Unwind_Sword cfa_offset;
    _Unwind_Word cfa_reg;
    const unsigned char *cfa_exp;
    enum {
      CFA_UNSET,
      CFA_REG_OFFSET,
      CFA_EXP
    } cfa_how;
  } regs;

  /* The PC described by the current frame state.  */
  void *pc;

  /* The information we care about from the CIE/FDE.  */
  _Unwind_Personality_Fn personality;
  _Unwind_Sword data_align;
  _Unwind_Word code_align;
  _Unwind_Word retaddr_column;
  unsigned char fde_encoding;
  unsigned char lsda_encodinhttp://mentorembedded.github.io/cxx-abi/exceptions.pdfg;
  unsigned char saw_z;
  unsigned char signal_frame;
  void *eh_ptr;
} _Unwind_FrameState;
```

### dwarf_cie
Common Information Elementの略．
最初の一部のメンバだけがある
```
/* The first few fields of a CIE.  The CIE_id field is 0 for a CIE,
   to distinguish it from a valid FDE.  FDEs are aligned to an addressing
   unit boundary, but the fields within are unaligned.  */
struct dwarf_cie
{
  uword length;
  sword CIE_id;
  ubyte version;
  unsigned char augmentation[];
} __attribute__ ((packed, aligned (__alignof__ (void *))));
```
### dwarf_fde
Frame Descriptor Elementの略
最初の一部のメンバだけがある．
```
/* The first few fields of an FDE.  */
struct dwarf_fde
{
  uword length;
  sword CIE_delta;
  unsigned char pc_begin[];
} __attribute__ ((packed, aligned (__alignof__ (void *))));
```
##関数
### __cxa_throw
####概要
throw構文によって最初に呼ばれる関数．リターンしない．例外オブジェクトから例外ヘッダを取り出す．unexpected_handler，terminate_handler，tinfo，destを保存．exception_classメンバをセット．uncaught_exceptionフラグをインクリメント．最後に_Unwind_RaiseExceptionを呼ぶ．
####引数
<dl>
<dt>void *obj</dt><dd>投げたオブジェクトのアドレス．</dd>
<dt>type_info *tinfo</dt><dd>型情報</dd>
<dt>void(*dest)(void*)</dt><dd>最終的にオブジェクトを破棄するデストラクタのポインタ</dd>
</dl>
####解説

### _Unwind_RaiseException
####概要
__cxa_throw()から呼ばれる．（Unwind-DWARFの場合これが呼ばれる）．例外オブジェクトが_Unwind_Exception型で渡される．この関数はハンドラが見つからないとかじゃない限りはリターンしない．
ループ処理は，まずfsを更新，その帰り値をもとにアンワインド処理を進めて，最後にコンテキストを更新．つまり，コンテキストはfsよりひとつ前の状態を指している．
####引数
<dl>
<dt></dt><dd></dd>
<dt></dt><dd></dd>
</dl>
####解説
###uw_init_context_1
####概要
最上位のスタックのコンテキストを初期化する．有効なレジスタはリターンアドレスとCFAの２つ．第２引数以降は組み込み関数で取得する.  

####引数
<dl>
<dt>_Unwind_Context</dt><dd>空のコンテキスト</dd>
<dt>void *outer_cfa</dt><dd>dwarfから取得したcfa</dd>
<dt>void *outer_ra</dt><dd>トップスタックのリターンアドレス</dd>
</dl>
####解説
###uw_frame_state_for
####概要
contextを与え，呼び出し元のFDEを検索し，それをデコードしてFrameStateを更新する．  contextのargs_sizeとlsda membersメンバも更新する．（呼び出し元のフレーム情報になる）  
_Unwind_Reason_Code型を返す．
####引数
<dl>
<dt>_Unwind_Context *context</dt><dd></dd>
<dt>_Unwind_FrameState *fs</dt><dd></dd>
</dl>
####解説
PCとcontext->basesからFDEを取得し，FDEからCIEを取得する．
次にフレーム情報をデコードする．
### _Unwind_RaiseException_Phase2
####概要
ハンドラの探索が終わった後に呼ばれる関数．ここで_Unwind_Context型の内容を書き換える処理を行う
### uw_install_context_1
####概要
####引数
<dl>
<dt>_Unwind_Context *current</dt><dd>RaiseExceptionのフレームのコンテキスト</dd>
<dt>_Unwind_Context *target</dt><dd>書き換え先のフレーム(funcA)ただし，リターンアドレスはlanding pad</dd>
</dl>
####解説
### _Unwind_Resume
####概要
####引数
<dl>
<dt></dt><dd></dd>
<dt></dt><dd></dd>
</dl>
####解説
####引数
<dl>
<dt></dt><dd></dd>
<dt></dt><dd></dd>
</dl>
####解説
***
テンプレ
###関数名
####概要
####引数
<dl>
<dt></dt><dd></dd>
<dt></dt><dd></dd>
</dl>
####解説