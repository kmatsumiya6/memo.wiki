シグナルについてまとめる
#構造体
##siginfo_t
128バイトのデータ構造．シグナルの発生に関する情報が入ってる．
**sigaction**構造体の**sa_flags**メンバが**SA_SIGINFO**になってたら，シグナルハンドラ関数の第２引数に使われる．
```
typedef struct {
	int si_signo;    //配送されるシグナル番号
	int si_code;    //シグナルの発生元を示すコード（SI_USER, S_KERNELなど）
	union sigval si_value;
	int si_errno;    //シグナルを発生させることになったエラーコード
	pid_t si_pid;
	uid_t si_uid;
	void *si_addr;
	int si_status;
	int si_band;
} siginfo_t;
```
##sigaction
```
struct sigaction {
    void     (*sa_handler)(int);    //シグナルの動作を設定．
    void     (*sa_sigaction)(int, siginfo_t *, void *);    //シグナルの扱い方を設定
    sigset_t   sa_mask;    //sigset_t型でシグナルハンドラ実行時のマスク設定
    int        sa_flags;
    void     (*sa_restorer)(void);
};
```
コメントに書ききれない説明は下の表に書く  

|メンバ|解説|
|---|---|
|sa_handler|シグナルハンドラへのポインタだったり，標準動作(SIG_DFL)(=1)，<br>シグナルの無視(SIG_IGN)(=0)を設定．|
|sa_flags|いろいろある．シグナルハンドラに付加情報残す(SA_SIGINFO)，<br>シグナルハンドラ専用のスタック準備(SA_ONSTACK)，SIGCHLDにのみ適用されて，<br>プロセス終了時にゾンビプロセスにならない(SA_NOCLDWAIT)とかとか|

##sigframe
シグナルハンドラ呼ぶときに，ユーザスタックにつむスタックフレーム
```
struct rt_sigframe
{
    char __user *pretcode;
    int sig;
    struct siginfo __user *pinfo;
    void __user *puc;
    struct siginfo info;
    struct ucontext uc;
    struct _fpstate fpstate;
    char retcode[8];
};
```
##sigcontext
```
struct sigcontext
{
 unsigned short gs, __gsh;
 unsigned short fs, __fsh;
 unsigned short es, __esh;
 unsigned short ds, __dsh;
 unsigned long edi;
 unsigned long esi;
 unsigned long ebp;
 unsigned long esp;
 unsigned long ebx;
 unsigned long edx;
 unsigned long ecx;
 unsigned long eax;
 unsigned long trapno;
 unsigned long err;
 unsigned long eip;
 unsigned short cs, __csh;
 unsigned long eflags;
 unsigned long esp_at_signal;
 unsigned short ss, __ssh;
 struct _fpstate * fpstate;
 unsigned long oldmask;
 unsigned long cr2;
};
```
##pt_regs
```
struct pt_regs {
	long ebx;
	long ecx;
	long edx;
	long esi;
	long edi;
	long ebp;
	long eax;
	int  xds;
	int  xes;
	int  xfs;
	int  xgs;
	long orig_eax;
	long eip;
	int  xcs;
	long eflags;
	long esp;
	int  xss;
};
```
##sigqueue
sigpending構造体にキューイングされるシグナルの型
```
struct sigqueue {
        struct list_head list;
        int flags;
        siginfo_t info;
        struct user_struct *user;
};
```
##sigpending
シグナルのキューを管理する構造体．signalでマスクされているシグナルは破棄する．
ようは，同じシグナルをキューイングしないようにする．
```
struct sigpending {
        struct list_head list;    //sigqueue型をつなぐ
        sigset_t signal;    //シグナルマスク
};
```
##
#関数
##specific_send_sig_info()
###概要
指定されたプロセスひとつにシグナルを送る
###引数
<dl>
<dt>sig</dt><dd></dd>
<dt>info</dt><dd></dd>
<dt>t</dt><dd></dd>
</dl>
###解説
##send_signal()
###概要
保留中シグナルキューにシグナルを登録する．
###引数
<dl>
<dt></dt><dd></dd>
<dt></dt><dd></dd>
</dl>
###解説
##handle_signal()
###概要
シグナルハンドラを呼ぶ準備をする．**do_signal()**から呼ばれる．***setup_frame()**でユーザスタックを準備して，シグナルに対応するフラグの値を確認する．<br>
シグナルハンドラを実行中はマスクしているシグナルをブロックする．**recalc_sigpending()**で，ブロックしてない保留中のシグナルを調べて，あれば，**TIF_SIGPENDING**を設定する．
###引数
###解説
##setup_frame()
###概要
**handle_signal()**から呼ばれる．シグナルハンドラを呼ぶときに，ユーザスタックにフレームを積む．<br>
カーネルスタック書き換えて，シグナルハンドラ呼ぶようにする．
###引数
<dl>
<dt>sig</dt><dd>シグナル番号</dd>
<dt>ka</dt><dd>ksigaction構造体のアドレス</dd>
<dt>oldset</dt><dd>ブロックするシグナルのビットマスク配列のアドレス</dd>
<dt>regs</dt><dd>ユーザモードのレジスタを退避しているカーネルスタックのアドレス</dd>
</dl>
###解説
ユーザスタックに積まれるデータを示す．（上が下位アドレス．スタックの成長方向は上むき）  

|積まれるデータ|内容|
|---|---|
|pretcode|シグナルハンドラの戻りアドレス(sys_sigreturnを実行するコード行）|
|sig|シグナルハンドラの引数|
|sc|ハードウェアコンテキスト（sigcontext型の構造体|
|fpstate|浮動小数点レジスタ|
|extramask|ブロックするシグナル|
|retcode|シグナルフレームを判定する目印（sigreturnのアドレスだけど，今は使われてない）|
カーネルスタックを次のように変更して，ユーザモードへ戻るとき，シグナルハンドラへ制御が移るようにする．  
```
regs->esp = (unsigned long) frame;    //計算して求めた値
regs->eip = (unsigned long) ka->sa.sa_handler;    //シグナルハンドラのアドレス
regs->eax = (unsigned long) sig;    //シグナルハンドラの引数（シグナル番号）
regs->edx = regs->ecx = 0;    //
regs->xds = regs->xes = regs->xss = __USER_DS    //標準設定に戻す
regs->xcs = __USER_CS;    //標準設定に戻す
```
##get_sigframe()
###概要
setup_frame()から呼ばれる．ユーザスタックのフレーム先頭位置を計算する．
**(プロセススタックの先頭esp - sigframeのサイズ) & 0xfffffff8**を計算．アンド演算で８バイト境界に合わせる．
###引数
###解説
***
テンプレ
##関数名
###概要
###引数
<dl>
<dt></dt><dd></dd>
<dt></dt><dd></dd>
</dl>
###解説