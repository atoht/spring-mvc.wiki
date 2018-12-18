#!/usr/bin/perl

use Spreadsheet::WriteExcel;
use Encode;#
use DBI;
use Data::Dump qw(dump);

my @csv_head =();
my @csv_date;

@d = ("a","b","v","d");
print @d,"\n";

&getDbDate();
print   "dfdfdfdf", @csv_head, "\n";
print   "--------dfdfdfdf", dump(@csv_date), "\n";



sub getDbDate{
my $dbname="xe";
my $user = "testdemo";
my $passwd = "admin";
my @cols=('A:A','B:B','C:C','D:D','E:E','F:F','G:G','H:H','I:I','J:J',
'K:K','L:L','M:M','N:N','O:O','P:P','Q:Q','R:R','S:S','T:T','U:U',
'V:V','W:W','X:X','Y:Y','Z:Z','AA:A','BB:B','CC:C','DD:D','EE:E',
'FF:F','GG:G','HH:H','II:I','JJ:J','KK:K','LL:L','MM:M','NN:N',
'OO:O','PP:P','QQ:Q','RR:R','SS:S','TT:T','UU:U','VV:V','WW:W',
'XX:X','YY:Y','ZZ:Z');

my $dbh=DBI->connect("dbi:Oracle:$dbname",$user,$passwd) or die "can't connect to database";
my $sth = $dbh->prepare("select * from emp");
$sth->execute;
my @cols_name = @{$sth->{'NAME'}}; #从数据库查询结果的列名
if ($#cols_name > $#cols){
print "result table fields overflow!(max num. > ",($#cols+1),")\n";
exit;
}
print "write to excel..\n";

#创建表格文件
my $excel = Spreadsheet::WriteExcel->new("test.xls") || die "文件创建失败:$!";
#添加sheet页
my $sheet = $excel->add_worksheet('result');
#表的格式
my $title_style = $excel->add_format();
$title_style->set_size(11);
$title_style->set_align('center');
my $sheet_col = 0; #sheet列
#将结果写入表格
$sheet_col++;
my $format3 = $excel->add_format(align => merge);
$sheet->merge_range(0,0,0,1,'dfsd',$format3);
for (my $i=0;$i<=$#cols_name ;$i++) #列信息
{
$sheet->set_column($cols[$i], length($cols_name[$i])+8);

$sheet->write($sheet_col,$i,$cols_name[$i],$title_style);
}
#冻结表首行
$sheet->freeze_panes(1, 0);
while (my @row = $sth->fetchrow_array)
{
        $sheet_col++;
        for (my $i=0;$i<=$#cols_name ;$i++)
        {
                next if ($row[$i] eq ''); #无信息，就不写入
                Encode::_utf8_on($row[$i]); #把$row[i]当作utf8来处理

                $sheet->write($sheet_col, $i,$row[$i]);
        }
}
print "finish!\n";

$sth->finish();#Indicates to DBI that you are finished with the statement

$dbh->disconnect;

#关闭操作excel的对象.
$excel->close();
}