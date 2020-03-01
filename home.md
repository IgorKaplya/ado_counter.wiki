[\[toc\]]{#toc label="toc"}

Unit dorm {#dorm}
=========

Description
-----------

\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*
Copyright 2010-2015 Daniele Teti

Licensed under the Apache License, Version 2.0 (the \"License\"); you
may not use this file except in compliance with the License. You may
obtain a copy of the License at

<http://www.apache.org/licenses/LICENSE-2.0>

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an \"AS IS\" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.
\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*

Overview
--------

\[\\texttt{\\begin{ttfamily}TdormObjectList\\end{ttfamily} Class}\]

:   

\[\\texttt{\\begin{ttfamily}TSession\\end{ttfamily} Class}\]

:   

Classes, Interfaces, Objects and Records
----------------------------------------

### **TdormObjectList Class** {#tdormobjectlist-class .unnumbered}

### TdormObjectList Class {#tdormobjectlist-class-1 .unnumbered}

[\[dorm.TdormObjectList\]]{#dorm.TdormObjectList
label="dorm.TdormObjectList"}

#### **Hierarchy** {#hierarchy .unnumbered}

TdormObjectList $>$ TObjectList

#### **Description** {#description-1 .unnumbered}

In DelphiXE you cannot use directly TObjectList$<$T$>$ because GetItem
method is private. SO you have to use a specific typed list as this
sample show. However, you can avoid default delphi collections and use
whatever list you want. The only requirements are the following methods:
- function Add(Object: TObject) - procedure Clear - property Count:
Integer - function GetItem(Index: Integer): TObject

#### **Methods** {#methods .unnumbered}

##### GetElement {#getelement .unnumbered}

[\[dorm.TdormObjectList-GetElement\]]{#dorm.TdormObjectList-GetElement
label="dorm.TdormObjectList-GetElement"}

public function GetElement(Index: Integer): T;

### **TSession Class** {#tsession-class .unnumbered}

### TSession Class {#tsession-class-1 .unnumbered}

[\[dorm.TSession\]]{#dorm.TSession label="dorm.TSession"}

#### **Hierarchy** {#hierarchy-1 .unnumbered}

TSession $>$

TdormInterfacedObject

([\[dorm.Commons.TdormInterfacedObject\]](#dorm.Commons.TdormInterfacedObject){reference-type="ref"
reference="dorm.Commons.TdormInterfacedObject"}) $>$ TInterfacedObject

#### **Properties** {#properties .unnumbered}

[\[dorm.TSession-OnBeforePersistObject\]]{#dorm.TSession-OnBeforePersistObject
label="dorm.TSession-OnBeforePersistObject"}

public property OnBeforePersistObject: TdormSessionPersistEvent read
FOnBeforePersistObject write FOnBeforePersistObject;

session
events[\[dorm.TSession-OnAfterPersistObject\]]{#dorm.TSession-OnAfterPersistObject
label="dorm.TSession-OnAfterPersistObject"}

public property OnAfterPersistObject: TdormSessionPersistEvent read
FOnAfterPersistObject write FOnAfterPersistObject;

[\[dorm.TSession-OnBeforeConfigureStrategy\]]{#dorm.TSession-OnBeforeConfigureStrategy
label="dorm.TSession-OnBeforeConfigureStrategy"}

public property OnBeforeConfigureStrategy: TdormStrategyConfigEvent read
FOnBeforeConfigureStrategy write FOnBeforeConfigureStrategy;

strategy events

#### **Fields** {#fields .unnumbered}

[\[dorm.TSession-FCTX\]]{#dorm.TSession-FCTX label="dorm.TSession-FCTX"}

protected FCTX: TRttiContext;

[\[dorm.TSession-FMappingStrategy\]]{#dorm.TSession-FMappingStrategy
label="dorm.TSession-FMappingStrategy"}

protected FMappingStrategy: ICacheMappingStrategy;

#### **Methods** {#methods-1 .unnumbered}

##### DoSessionOnBeforePersistObject {#dosessiononbeforepersistobject .unnumbered}

[\[dorm.TSession-DoSessionOnBeforePersistObject\]]{#dorm.TSession-DoSessionOnBeforePersistObject
label="dorm.TSession-DoSessionOnBeforePersistObject"}

protected procedure DoSessionOnBeforePersistObject(AObject: TObject);

events

##### DoSessionOnAfterPersistObject {#dosessiononafterpersistobject .unnumbered}

[\[dorm.TSession-DoSessionOnAfterPersistObject\]]{#dorm.TSession-DoSessionOnAfterPersistObject
label="dorm.TSession-DoSessionOnAfterPersistObject"}

protected procedure DoSessionOnAfterPersistObject(AObject: TObject);

##### CreateSession {#createsession .unnumbered}

[\[dorm.TSession-CreateSession\]]{#dorm.TSession-CreateSession
label="dorm.TSession-CreateSession"}

protected constructor CreateSession(Environment: TdormEnvironment);
overload; virtual;

##### CreateLogger {#createlogger .unnumbered}

[\[dorm.TSession-CreateLogger\]]{#dorm.TSession-CreateLogger
label="dorm.TSession-CreateLogger"}

protected function CreateLogger: IdormLogger;

Validations

##### GetPackageName {#getpackagename .unnumbered}

[\[dorm.TSession-GetPackageName\]]{#dorm.TSession-GetPackageName
label="dorm.TSession-GetPackageName"}

protected class function GetPackageName(AMappingTable: TMappingTable;
const AClassName: string): string;

##### GetStrategy {#getstrategy .unnumbered}

[\[dorm.TSession-GetStrategy\]]{#dorm.TSession-GetStrategy
label="dorm.TSession-GetStrategy"}

protected function GetStrategy: IdormPersistStrategy;

##### InsertHasManyRelation {#inserthasmanyrelation .unnumbered}

[\[dorm.TSession-InsertHasManyRelation\]]{#dorm.TSession-InsertHasManyRelation
label="dorm.TSession-InsertHasManyRelation"}

protected procedure InsertHasManyRelation(AMappingTable: TMappingTable;
AIdValue: TValue; ARttiType: TRttiType; AObject: TObject);

##### PersistHasManyRelation {#persisthasmanyrelation .unnumbered}

[\[dorm.TSession-PersistHasManyRelation\]]{#dorm.TSession-PersistHasManyRelation
label="dorm.TSession-PersistHasManyRelation"}

protected procedure PersistHasManyRelation(AMappingTable: TMappingTable;
AIdValue: TValue; ARttiType: TRttiType; AObject: TObject);

##### PersistHasOneRelation {#persisthasonerelation .unnumbered}

[\[dorm.TSession-PersistHasOneRelation\]]{#dorm.TSession-PersistHasOneRelation
label="dorm.TSession-PersistHasOneRelation"}

protected procedure PersistHasOneRelation(AMappingTable: TMappingTable;
AIdValue: TValue; ARttiType: TRttiType; AObject: TObject);

##### InsertHasOneRelation {#inserthasonerelation .unnumbered}

[\[dorm.TSession-InsertHasOneRelation\]]{#dorm.TSession-InsertHasOneRelation
label="dorm.TSession-InsertHasOneRelation"}

protected procedure InsertHasOneRelation(AMappingTable: TMappingTable;
AIdValue: TValue; ARttiType: TRttiType; AObject: TObject);

##### FixBelongsToRelation {#fixbelongstorelation .unnumbered}

[\[dorm.TSession-FixBelongsToRelation\]]{#dorm.TSession-FixBelongsToRelation
label="dorm.TSession-FixBelongsToRelation"}

protected procedure FixBelongsToRelation(AMappingTable: TMappingTable;
AIdValue: TValue; ARttiType: TRttiType; AObject: TObject);

##### DeleteHasManyRelation {#deletehasmanyrelation .unnumbered}

[\[dorm.TSession-DeleteHasManyRelation\]]{#dorm.TSession-DeleteHasManyRelation
label="dorm.TSession-DeleteHasManyRelation"}

protected procedure DeleteHasManyRelation(AMappingTable: TMappingTable;
AIdValue: TValue; ARttiType: TRttiType; AObject: TObject);

##### DeleteHasOneRelation {#deletehasonerelation .unnumbered}

[\[dorm.TSession-DeleteHasOneRelation\]]{#dorm.TSession-DeleteHasOneRelation
label="dorm.TSession-DeleteHasOneRelation"}

protected procedure DeleteHasOneRelation(AMappingTable: TMappingTable;
AIdValue: TValue; ARttiType: TRttiType; AObject: TObject);

##### LoadHasManyRelation {#loadhasmanyrelation .unnumbered}

[\[dorm.TSession-LoadHasManyRelation\]]{#dorm.TSession-LoadHasManyRelation
label="dorm.TSession-LoadHasManyRelation"}

protected procedure LoadHasManyRelation(ATableMapping: TMappingTable;
AIdValue: TValue; ARttiType: TRttiType; AObject: TObject;
AConsiderLazyLoading: boolean = true);

##### LoadHasManyRelationByPropertyName {#loadhasmanyrelationbypropertyname .unnumbered}

[\[dorm.TSession-LoadHasManyRelationByPropertyName\]]{#dorm.TSession-LoadHasManyRelationByPropertyName
label="dorm.TSession-LoadHasManyRelationByPropertyName"}

protected procedure LoadHasManyRelationByPropertyName(AIdValue: TValue;
ARttiType: TRttiType; AClassName: string; APropertyName: string; var
AObject: TObject);

##### LoadHasOneRelation {#loadhasonerelation .unnumbered}

[\[dorm.TSession-LoadHasOneRelation\]]{#dorm.TSession-LoadHasOneRelation
label="dorm.TSession-LoadHasOneRelation"}

protected procedure LoadHasOneRelation(ATableMapping: TMappingTable;
AIdValue: TValue; ARttiType: TRttiType; AObject: TObject;
AConsiderLazyLoading: boolean = true);

##### LoadBelongsToRelation {#loadbelongstorelation .unnumbered}

[\[dorm.TSession-LoadBelongsToRelation\]]{#dorm.TSession-LoadBelongsToRelation
label="dorm.TSession-LoadBelongsToRelation"}

protected procedure LoadBelongsToRelation(ATableMapping: TMappingTable;
AIdValue: TValue; ARttiType: TRttiType; AObject: TObject;
AConsiderLazyLoading: boolean = true);

##### LoadHasOneRelationByPropertyName {#loadhasonerelationbypropertyname .unnumbered}

[\[dorm.TSession-LoadHasOneRelationByPropertyName\]]{#dorm.TSession-LoadHasOneRelationByPropertyName
label="dorm.TSession-LoadHasOneRelationByPropertyName"}

protected procedure LoadHasOneRelationByPropertyName(AIdValue: TValue;
ARttiType: TRttiType; AClassName: string; APropertyName: string; var
AObject: TObject);

##### LoadBelongsToRelationByPropertyName {#loadbelongstorelationbypropertyname .unnumbered}

[\[dorm.TSession-LoadBelongsToRelationByPropertyName\]]{#dorm.TSession-LoadBelongsToRelationByPropertyName
label="dorm.TSession-LoadBelongsToRelationByPropertyName"}

protected procedure LoadBelongsToRelationByPropertyName(AIdValue:
TValue; ARttiType: TRttiType; AClassName, APropertyName: string; var
AObject: TObject); virtual;

##### Load {#load .unnumbered}

[\[dorm.TSession-Load\]]{#dorm.TSession-Load label="dorm.TSession-Load"}

protected function Load(ATypeInfo: PTypeInfo; const Value: TValue):
TObject; overload;

##### SetLazyLoadFor {#setlazyloadfor .unnumbered}

[\[dorm.TSession-SetLazyLoadFor\]]{#dorm.TSession-SetLazyLoadFor
label="dorm.TSession-SetLazyLoadFor"}

protected procedure SetLazyLoadFor(ATypeInfo: PTypeInfo; const
APropertyName: string; const Value: boolean);

Internal use

##### IsNullKey {#isnullkey .unnumbered}

[\[dorm.TSession-IsNullKey\]]{#dorm.TSession-IsNullKey
label="dorm.TSession-IsNullKey"}

protected function IsNullKey(ATableMap: TMappingTable; const AValue:
TValue): boolean;

function FindOne(AItemClassInfo: PTypeInfo; Criteria: ICriteria;
FillOptions: TdormFillOptions = \[\]; FreeCriteria: Boolean = true) :
TObject; overload; deprecated;

##### AddAsLoadedObject {#addasloadedobject .unnumbered}

[\[dorm.TSession-AddAsLoadedObject\]]{#dorm.TSession-AddAsLoadedObject
label="dorm.TSession-AddAsLoadedObject"}

protected procedure AddAsLoadedObject(AObject: TObject; AMappingField:
TMappingField); overload;

##### AddAsLoadedObject {#addasloadedobject-1 .unnumbered}

[\[dorm.TSession-AddAsLoadedObject\]]{#dorm.TSession-AddAsLoadedObject
label="dorm.TSession-AddAsLoadedObject"}

protected procedure AddAsLoadedObject(ACollection: IWrappedList;
AMappingField: TMappingField); overload;

##### IsAlreadyLoaded {#isalreadyloaded .unnumbered}

[\[dorm.TSession-IsAlreadyLoaded\]]{#dorm.TSession-IsAlreadyLoaded
label="dorm.TSession-IsAlreadyLoaded"}

protected function IsAlreadyLoaded(ATypeInfo: PTypeInfo; AValue: TValue;
out AOutObject: TObject): boolean;

##### GetLoadedObjectHashCode {#getloadedobjecthashcode .unnumbered}

[\[dorm.TSession-GetLoadedObjectHashCode\]]{#dorm.TSession-GetLoadedObjectHashCode
label="dorm.TSession-GetLoadedObjectHashCode"}

protected function GetLoadedObjectHashCode(AObject: TObject;
AMappingField: TMappingField): string; overload;

##### GetLoadedObjectHashCode {#getloadedobjecthashcode-1 .unnumbered}

[\[dorm.TSession-GetLoadedObjectHashCode\]]{#dorm.TSession-GetLoadedObjectHashCode
label="dorm.TSession-GetLoadedObjectHashCode"}

protected function GetLoadedObjectHashCode(ATypeInfo: PTypeInfo; AValue:
TValue) : string; overload;

##### InternalUpdate {#internalupdate .unnumbered}

[\[dorm.TSession-InternalUpdate\]]{#dorm.TSession-InternalUpdate
label="dorm.TSession-InternalUpdate"}

protected procedure InternalUpdate(AObject: TObject; AValidaetable:
TdormValidateable; AOnlyChild: boolean = false);

##### InternalInsert {#internalinsert .unnumbered}

[\[dorm.TSession-InternalInsert\]]{#dorm.TSession-InternalInsert
label="dorm.TSession-InternalInsert"}

protected function InternalInsert(AObject: TObject; AValidaetable:
TdormValidateable): TValue;

##### InternalDelete {#internaldelete .unnumbered}

[\[dorm.TSession-InternalDelete\]]{#dorm.TSession-InternalDelete
label="dorm.TSession-InternalDelete"}

protected procedure InternalDelete(AObject: TObject; AValidaetable:
TdormValidateable);

##### CheckChangedRows {#checkchangedrows .unnumbered}

[\[dorm.TSession-CheckChangedRows\]]{#dorm.TSession-CheckChangedRows
label="dorm.TSession-CheckChangedRows"}

protected procedure CheckChangedRows(const HowManyChangedRows: Integer);

##### Create {#create .unnumbered}

[\[dorm.TSession-Create\]]{#dorm.TSession-Create
label="dorm.TSession-Create"}

public constructor Create(Environment: TdormEnvironment); overload;
virtual;

##### Destroy {#destroy .unnumbered}

[\[dorm.TSession-Destroy\]]{#dorm.TSession-Destroy
label="dorm.TSession-Destroy"}

public destructor Destroy; override;

##### GetEnv {#getenv .unnumbered}

[\[dorm.TSession-GetEnv\]]{#dorm.TSession-GetEnv
label="dorm.TSession-GetEnv"}

public function GetEnv: string;

Environments

##### Qualified {#qualified .unnumbered}

[\[dorm.TSession-Qualified\]]{#dorm.TSession-Qualified
label="dorm.TSession-Qualified"}

public class function Qualified(AMappingTable: TMappingTable; const
AClassName: string): string;

Utils

##### BuildDatabase {#builddatabase .unnumbered}

[\[dorm.TSession-BuildDatabase\]]{#dorm.TSession-BuildDatabase
label="dorm.TSession-BuildDatabase"}

public procedure BuildDatabase;

##### Clone {#clone .unnumbered}

[\[dorm.TSession-Clone\]]{#dorm.TSession-Clone
label="dorm.TSession-Clone"}

public function Clone$<$T: class, constructor$>$(Obj: T): T;

##### CopyObject {#copyobject .unnumbered}

[\[dorm.TSession-CopyObject\]]{#dorm.TSession-CopyObject
label="dorm.TSession-CopyObject"}

public procedure CopyObject(SourceObject, TargetObject: TObject);

##### GetLogger {#getlogger .unnumbered}

[\[dorm.TSession-GetLogger\]]{#dorm.TSession-GetLogger
label="dorm.TSession-GetLogger"}

public function GetLogger: IdormLogger;

##### Strategy {#strategy .unnumbered}

[\[dorm.TSession-Strategy\]]{#dorm.TSession-Strategy
label="dorm.TSession-Strategy"}

public function Strategy: IdormPersistStrategy;

##### OIDIsSet {#oidisset .unnumbered}

[\[dorm.TSession-OIDIsSet\]]{#dorm.TSession-OIDIsSet
label="dorm.TSession-OIDIsSet"}

public function OIDIsSet(AObject: TObject): boolean;

##### ClearOID {#clearoid .unnumbered}

[\[dorm.TSession-ClearOID\]]{#dorm.TSession-ClearOID
label="dorm.TSession-ClearOID"}

public procedure ClearOID(AObject: TObject);

##### ForEach {#foreach .unnumbered}

[\[dorm.TSession-ForEach\]]{#dorm.TSession-ForEach
label="dorm.TSession-ForEach"}

public procedure ForEach$<$T: class$>$(List: TObjectList$<$T$>$; AProc:
TProc$<$T$>$); overload;

##### ForEach {#foreach-1 .unnumbered}

[\[dorm.TSession-ForEach\]]{#dorm.TSession-ForEach
label="dorm.TSession-ForEach"}

public procedure ForEach$<$T: class$>$(List: IWrappedList; AProc:
TProc$<$T$>$); overload;

##### Filter {#filter .unnumbered}

[\[dorm.TSession-Filter\]]{#dorm.TSession-Filter
label="dorm.TSession-Filter"}

public function Filter$<$T: class$>$(ACollection: IWrappedList; AFunc:
TPredicate$<$T$>$) : IWrappedList; overload;

##### Configure {#configure .unnumbered}

[\[dorm.TSession-Configure\]]{#dorm.TSession-Configure
label="dorm.TSession-Configure"}

public procedure Configure(APersistenceConfiguration: TTextReader;
AMappingConfiguration: TTextReader = nil;
AOwnPersistenceConfigurationReader: boolean = true;
AOwnMappingConfigurationReader: boolean = true);

Configuration

##### CreateConfigured {#createconfigured .unnumbered}

[\[dorm.TSession-CreateConfigured\]]{#dorm.TSession-CreateConfigured
label="dorm.TSession-CreateConfigured"}

public class function CreateConfigured(APersistenceConfiguration:
TTextReader; AMappingConfiguration: TTextReader; AEnvironment:
TdormEnvironment) : TSession; overload;

##### CreateConfigured {#createconfigured-1 .unnumbered}

[\[dorm.TSession-CreateConfigured\]]{#dorm.TSession-CreateConfigured
label="dorm.TSession-CreateConfigured"}

public class function CreateConfigured(APersistenceConfiguration:
TTextReader; AEnvironment: TdormEnvironment): TSession; overload;

##### CreateConfigured {#createconfigured-2 .unnumbered}

[\[dorm.TSession-CreateConfigured\]]{#dorm.TSession-CreateConfigured
label="dorm.TSession-CreateConfigured"}

public class function CreateConfigured(APersistenceConfigurationFile:
string; AEnvironment: TdormEnvironment): TSession; overload;

##### Persist {#persist .unnumbered}

[\[dorm.TSession-Persist\]]{#dorm.TSession-Persist
label="dorm.TSession-Persist"}

public function Persist(AObject: TObject): TObject;

Persistence

##### HandleDirtyPersist {#handledirtypersist .unnumbered}

[\[dorm.TSession-HandleDirtyPersist\]]{#dorm.TSession-HandleDirtyPersist
label="dorm.TSession-HandleDirtyPersist"}

public procedure HandleDirtyPersist(AIdValue: TValue; AObject: TObject;
AValidateable: TdormValidateable);

##### Insert {#insert .unnumbered}

[\[dorm.TSession-Insert\]]{#dorm.TSession-Insert
label="dorm.TSession-Insert"}

public function Insert(AObject: TObject): TValue; overload;

##### Save {#save .unnumbered}

[\[dorm.TSession-Save\]]{#dorm.TSession-Save label="dorm.TSession-Save"}

public function Save(AObject: TObject): TValue; overload; deprecated
'Use Insert instead';

Warning: this symbol is deprecated: Use Insert instead

##### InsertAndFree {#insertandfree .unnumbered}

[\[dorm.TSession-InsertAndFree\]]{#dorm.TSession-InsertAndFree
label="dorm.TSession-InsertAndFree"}

public function InsertAndFree(AObject: TObject): TValue;

##### Update {#update .unnumbered}

[\[dorm.TSession-Update\]]{#dorm.TSession-Update
label="dorm.TSession-Update"}

public procedure Update(AObject: TObject);

##### UpdateAndFree {#updateandfree .unnumbered}

[\[dorm.TSession-UpdateAndFree\]]{#dorm.TSession-UpdateAndFree
label="dorm.TSession-UpdateAndFree"}

public procedure UpdateAndFree(AObject: TObject);

##### Save {#save-1 .unnumbered}

[\[dorm.TSession-Save\]]{#dorm.TSession-Save label="dorm.TSession-Save"}

public procedure Save(dormUOW: TdormUOW); overload;

##### Delete {#delete .unnumbered}

[\[dorm.TSession-Delete\]]{#dorm.TSession-Delete
label="dorm.TSession-Delete"}

public procedure Delete(AObject: TObject);

##### DeleteAndFree {#deleteandfree .unnumbered}

[\[dorm.TSession-DeleteAndFree\]]{#dorm.TSession-DeleteAndFree
label="dorm.TSession-DeleteAndFree"}

public procedure DeleteAndFree(AObject: TObject);

##### PersistCollection {#persistcollection .unnumbered}

[\[dorm.TSession-PersistCollection\]]{#dorm.TSession-PersistCollection
label="dorm.TSession-PersistCollection"}

public function PersistCollection(ACollection: TObject): TObject;
overload;

##### PersistCollection {#persistcollection-1 .unnumbered}

[\[dorm.TSession-PersistCollection\]]{#dorm.TSession-PersistCollection
label="dorm.TSession-PersistCollection"}

public function PersistCollection(ACollection: IWrappedList):
IWrappedList; overload;

##### InsertCollection {#insertcollection .unnumbered}

[\[dorm.TSession-InsertCollection\]]{#dorm.TSession-InsertCollection
label="dorm.TSession-InsertCollection"}

public procedure InsertCollection(ACollection: TObject);

##### UpdateCollection {#updatecollection .unnumbered}

[\[dorm.TSession-UpdateCollection\]]{#dorm.TSession-UpdateCollection
label="dorm.TSession-UpdateCollection"}

public procedure UpdateCollection(ACollection: TObject);

##### DeleteCollection {#deletecollection .unnumbered}

[\[dorm.TSession-DeleteCollection\]]{#dorm.TSession-DeleteCollection
label="dorm.TSession-DeleteCollection"}

public procedure DeleteCollection(ACollection: TObject);

##### GetObjectStatus {#getobjectstatus .unnumbered}

[\[dorm.TSession-GetObjectStatus\]]{#dorm.TSession-GetObjectStatus
label="dorm.TSession-GetObjectStatus"}

public function GetObjectStatus(AObject: TObject): TdormObjectStatus;

##### IsObjectStatusAvailable {#isobjectstatusavailable .unnumbered}

[\[dorm.TSession-IsObjectStatusAvailable\]]{#dorm.TSession-IsObjectStatusAvailable
label="dorm.TSession-IsObjectStatusAvailable"}

public function IsObjectStatusAvailable(AObject: TObject): boolean;

##### SetObjectStatus {#setobjectstatus .unnumbered}

[\[dorm.TSession-SetObjectStatus\]]{#dorm.TSession-SetObjectStatus
label="dorm.TSession-SetObjectStatus"}

public procedure SetObjectStatus(AObject: TObject; AStatus:
TdormObjectStatus; ARaiseExceptionIfNotExists: boolean = true);

##### SetObjectVersion {#setobjectversion .unnumbered}

[\[dorm.TSession-SetObjectVersion\]]{#dorm.TSession-SetObjectVersion
label="dorm.TSession-SetObjectVersion"}

public procedure SetObjectVersion(AObject: TObject; AVersion: Int64;
ARaiseExceptionIfNotExists: boolean = true);

##### SetObjectsStatus {#setobjectsstatus .unnumbered}

[\[dorm.TSession-SetObjectsStatus\]]{#dorm.TSession-SetObjectsStatus
label="dorm.TSession-SetObjectsStatus"}

public procedure SetObjectsStatus(ACollection: TObject; AStatus:
TdormObjectStatus; ARaiseExceptionIfNotExists: boolean = true);
overload;

##### SetObjectsStatus {#setobjectsstatus-1 .unnumbered}

[\[dorm.TSession-SetObjectsStatus\]]{#dorm.TSession-SetObjectsStatus
label="dorm.TSession-SetObjectsStatus"}

public procedure SetObjectsStatus(ACollection: IWrappedList; AStatus:
TdormObjectStatus; ARaiseExceptionIfNotExists: boolean = true;
ACallOnAfterLoad: boolean = true); overload;

##### GetCurrentAndIncrementObjectVersion {#getcurrentandincrementobjectversion .unnumbered}

[\[dorm.TSession-GetCurrentAndIncrementObjectVersion\]]{#dorm.TSession-GetCurrentAndIncrementObjectVersion
label="dorm.TSession-GetCurrentAndIncrementObjectVersion"}

public function GetCurrentAndIncrementObjectVersion(AObject: TObject;
out ACurrentVersion: Int64; ARaiseExceptionIfNotExists: boolean = true):
boolean;

##### IsDirty {#isdirty .unnumbered}

[\[dorm.TSession-IsDirty\]]{#dorm.TSession-IsDirty
label="dorm.TSession-IsDirty"}

public function IsDirty(AObject: TObject): boolean;

##### IsClean {#isclean .unnumbered}

[\[dorm.TSession-IsClean\]]{#dorm.TSession-IsClean
label="dorm.TSession-IsClean"}

public function IsClean(AObject: TObject): boolean;

##### IsUnknown {#isunknown .unnumbered}

[\[dorm.TSession-IsUnknown\]]{#dorm.TSession-IsUnknown
label="dorm.TSession-IsUnknown"}

public function IsUnknown(AObject: TObject): boolean;

##### LoadRelations {#loadrelations .unnumbered}

[\[dorm.TSession-LoadRelations\]]{#dorm.TSession-LoadRelations
label="dorm.TSession-LoadRelations"}

public procedure LoadRelations(AObject: TObject; ARelationsSet:
TdormRelations = \[drBelongsTo, drHasMany, drHasOne\];
AConsiderLazyLoading: boolean = true); overload;

##### LoadRelationsForEachElement {#loadrelationsforeachelement .unnumbered}

[\[dorm.TSession-LoadRelationsForEachElement\]]{#dorm.TSession-LoadRelationsForEachElement
label="dorm.TSession-LoadRelationsForEachElement"}

public procedure LoadRelationsForEachElement(AList: TObject;
ARelationsSet: TdormRelations = \[drBelongsTo, drHasMany, drHasOne\];
AConsiderLazyLoading: boolean = true); overload;

##### Load {#load-1 .unnumbered}

[\[dorm.TSession-Load\]]{#dorm.TSession-Load label="dorm.TSession-Load"}

public function Load(AClassType: TClass; Criteria: ICriteria; out
AObject: TObject) : boolean; overload;

Non generic version of Load$<$$>$

##### Load {#load-2 .unnumbered}

[\[dorm.TSession-Load\]]{#dorm.TSession-Load label="dorm.TSession-Load"}

public function Load(AClassType: TClass; Value: TValue; out AObject:
TObject) : boolean; overload;

##### Load {#load-3 .unnumbered}

[\[dorm.TSession-Load\]]{#dorm.TSession-Load label="dorm.TSession-Load"}

public function Load$<$T: class$>$(const Value: TValue): T; overload;

Load 0 or 1 object by OID (first parameter). The Session will create and
returned object of type $<$T$>$

##### Load {#load-4 .unnumbered}

[\[dorm.TSession-Load\]]{#dorm.TSession-Load label="dorm.TSession-Load"}

public function Load$<$T: class$>$(const Value: TValue; AObject:
TObject) : boolean; overload;

Load 0 or 1 object by OID (first parameter). The Session doesn't create
the object, just fill the instance passed on second parameter. This
function return true if the OID was found in database.

##### Load {#load-5 .unnumbered}

[\[dorm.TSession-Load\]]{#dorm.TSession-Load label="dorm.TSession-Load"}

public function Load$<$T: class$>$(ACriteria: ICriteria): T; overload;

Load 0 or 1 object by Criteria. The Session will create and returned
object of type $<$T$>$

##### LoadSQL {#loadsql .unnumbered}

[\[dorm.TSession-LoadSQL\]]{#dorm.TSession-LoadSQL
label="dorm.TSession-LoadSQL"}

public function LoadSQL$<$T: class$>$(const \_WhereClause : string;
\_WithNoLock : boolean = false): T;

Load 0 or 1 object by SQL-Whereclause. The Session will create and
returned object of type $<$T$>$

##### LoadList {#loadlist .unnumbered}

[\[dorm.TSession-LoadList\]]{#dorm.TSession-LoadList
label="dorm.TSession-LoadList"}

public procedure LoadList$<$T: class$>$(Criteria: ICriteria; AObject:
TObject); overload;

Load all the objects that satisfy the Criteria. The Session will fill
the list (ducktype) passed on 2nd parameter with objects of type $<$T$>$

##### LoadList {#loadlist-1 .unnumbered}

[\[dorm.TSession-LoadList\]]{#dorm.TSession-LoadList
label="dorm.TSession-LoadList"}

public procedure LoadList(AClassType: TClass; Criteria: ICriteria;
AObject: TObject); overload;

Load all the objects that satisfy the Criteria. The Session will fill
the list (ducktype) passed on 2nd parameter with objects of type $<$T$>$

##### LoadList {#loadlist-2 .unnumbered}

[\[dorm.TSession-LoadList\]]{#dorm.TSession-LoadList
label="dorm.TSession-LoadList"}

public function LoadList$<$T: class$>$(Criteria: ICriteria = nil):
TObjectList$<$T$>$; overload;

Load all the objects that satisfy the Criteria. The Session will create
and return a TObjectList with objects of type $<$T$>$

##### LoadList {#loadlist-3 .unnumbered}

[\[dorm.TSession-LoadList\]]{#dorm.TSession-LoadList
label="dorm.TSession-LoadList"}

public function LoadList(AClassType: TClass; Criteria: ICriteria = nil):
TObjectList$<$TObject$>$; overload;

##### LoadListSQL {#loadlistsql .unnumbered}

[\[dorm.TSession-LoadListSQL\]]{#dorm.TSession-LoadListSQL
label="dorm.TSession-LoadListSQL"}

public function LoadListSQL$<$T: class$>$(ASQLable: ISQLable):
TObjectList$<$T$>$; overload;

##### ExecuteCommand {#executecommand .unnumbered}

[\[dorm.TSession-ExecuteCommand\]]{#dorm.TSession-ExecuteCommand
label="dorm.TSession-ExecuteCommand"}

public function ExecuteCommand(ACommand: IdormCommand): Int64;

COMMANDERS

##### EnableLazyLoad {#enablelazyload .unnumbered}

[\[dorm.TSession-EnableLazyLoad\]]{#dorm.TSession-EnableLazyLoad
label="dorm.TSession-EnableLazyLoad"}

public procedure EnableLazyLoad(AClass: TClass; const APropertyName:
string);

utilities

##### DisableLazyLoad {#disablelazyload .unnumbered}

[\[dorm.TSession-DisableLazyLoad\]]{#dorm.TSession-DisableLazyLoad
label="dorm.TSession-DisableLazyLoad"}

public procedure DisableLazyLoad(AClass: TClass; const APropertyName:
string);

##### Count {#count .unnumbered}

[\[dorm.TSession-Count\]]{#dorm.TSession-Count
label="dorm.TSession-Count"}

public function Count(AClassType: TClass; ACriteria: ICriteria = nil):
Int64;

##### DeleteAll {#deleteall .unnumbered}

[\[dorm.TSession-DeleteAll\]]{#dorm.TSession-DeleteAll
label="dorm.TSession-DeleteAll"}

public procedure DeleteAll(AClassType: TClass);

##### FillList {#filllist .unnumbered}

[\[dorm.TSession-FillList\]]{#dorm.TSession-FillList
label="dorm.TSession-FillList"}

public procedure FillList$<$T: class$>$(ACollection: TObject; ACriteria:
ICriteria = nil); overload;

Find and List function FindOne$<$T: class$>$(Criteria: TdormCriteria;
FillOptions: TdormFillOptions = \[\]; FreeCriteria: Boolean = true): T;
overload; deprecated;

##### FillList {#filllist-1 .unnumbered}

[\[dorm.TSession-FillList\]]{#dorm.TSession-FillList
label="dorm.TSession-FillList"}

public procedure FillList(APTypeInfo: PTypeInfo; ACollection: TObject;
ACriteria: ICriteria = nil); overload;

##### FillListSQL {#filllistsql .unnumbered}

[\[dorm.TSession-FillListSQL\]]{#dorm.TSession-FillListSQL
label="dorm.TSession-FillListSQL"}

public procedure FillListSQL$<$T: class$>$(ACollection: TObject;
ASQLable: ISQLable); overload;

##### FillListSQL {#filllistsql-1 .unnumbered}

[\[dorm.TSession-FillListSQL\]]{#dorm.TSession-FillListSQL
label="dorm.TSession-FillListSQL"}

public procedure FillListSQL(APTypeInfo: PTypeInfo; ACollection:
TObject; ASQLable: ISQLable); overload;

##### Load {#load-6 .unnumbered}

[\[dorm.TSession-Load\]]{#dorm.TSession-Load label="dorm.TSession-Load"}

public function Load$<$T: class$>$(ASQLable: ISQLable): T; overload;

##### Load {#load-7 .unnumbered}

[\[dorm.TSession-Load\]]{#dorm.TSession-Load label="dorm.TSession-Load"}

public function Load(APTypeInfo: PTypeInfo; ASQLable: ISQLable):
TObject; overload;

##### ListAll {#listall .unnumbered}

[\[dorm.TSession-ListAll\]]{#dorm.TSession-ListAll
label="dorm.TSession-ListAll"}

public function ListAll$<$T: class$>$(): TObjectList$<$T$>$; deprecated;

Warning: this symbol is deprecated.

##### StartTransaction {#starttransaction .unnumbered}

[\[dorm.TSession-StartTransaction\]]{#dorm.TSession-StartTransaction
label="dorm.TSession-StartTransaction"}

public procedure StartTransaction;

transaction

##### Commit {#commit .unnumbered}

[\[dorm.TSession-Commit\]]{#dorm.TSession-Commit
label="dorm.TSession-Commit"}

public procedure Commit(RestartAfterCommit: boolean = false);

##### Rollback {#rollback .unnumbered}

[\[dorm.TSession-Rollback\]]{#dorm.TSession-Rollback
label="dorm.TSession-Rollback"}

public procedure Rollback;

##### IsInTransaction {#isintransaction .unnumbered}

[\[dorm.TSession-IsInTransaction\]]{#dorm.TSession-IsInTransaction
label="dorm.TSession-IsInTransaction"}

public function IsInTransaction: boolean;

##### GetMapping {#getmapping .unnumbered}

[\[dorm.TSession-GetMapping\]]{#dorm.TSession-GetMapping
label="dorm.TSession-GetMapping"}

public function GetMapping: ICacheMappingStrategy;

expose mapping

##### GetEntitiesNames {#getentitiesnames .unnumbered}

[\[dorm.TSession-GetEntitiesNames\]]{#dorm.TSession-GetEntitiesNames
label="dorm.TSession-GetEntitiesNames"}

public function GetEntitiesNames: TList$<$string$>$;

Types
-----

### **TdormStrategyConfigEvent** {#tdormstrategyconfigevent .unnumbered}

### TdormStrategyConfigEvent {#tdormstrategyconfigevent-1 .unnumbered}

[\[dorm-TdormStrategyConfigEvent\]]{#dorm-TdormStrategyConfigEvent
label="dorm-TdormStrategyConfigEvent"}

TdormStrategyConfigEvent = procedure(Sender: TObject;
AAdapterConfiguration: ISuperObject) of object;

### **TdormSessionPersistEvent** {#tdormsessionpersistevent .unnumbered}

### TdormSessionPersistEvent {#tdormsessionpersistevent-1 .unnumbered}

[\[dorm-TdormSessionPersistEvent\]]{#dorm-TdormSessionPersistEvent
label="dorm-TdormSessionPersistEvent"}

TdormSessionPersistEvent = procedure(Sender: TObject; AObject: TObject)
of object;

Unit dorm.adapter.Base {#dorm.adapter.Base}
======================

Overview
--------

\[\\texttt{\\begin{ttfamily}TBaseAdapter\\end{ttfamily} Class}\]

:   

Classes, Interfaces, Objects and Records
----------------------------------------

### **TBaseAdapter Class abstract** {#tbaseadapter-class-abstract .unnumbered}

### TBaseAdapter Class abstract {#tbaseadapter-class-abstract-1 .unnumbered}

[\[dorm.adapter.Base.TBaseAdapter\]]{#dorm.adapter.Base.TBaseAdapter
label="dorm.adapter.Base.TBaseAdapter"}

#### **Hierarchy** {#hierarchy-2 .unnumbered}

TBaseAdapter $>$

TdormInterfacedObject

([\[dorm.Commons.TdormInterfacedObject\]](#dorm.Commons.TdormInterfacedObject){reference-type="ref"
reference="dorm.Commons.TdormInterfacedObject"}) $>$ TInterfacedObject

#### **Methods** {#methods-2 .unnumbered}

##### GetWhereSQL {#getwheresql .unnumbered}

[\[dorm.adapter.Base.TBaseAdapter-GetWhereSQL\]]{#dorm.adapter.Base.TBaseAdapter-GetWhereSQL
label="dorm.adapter.Base.TBaseAdapter-GetWhereSQL"}

protected function GetWhereSQL(ACriteria: ICriteria; AMappingTable:
TMappingTable) : string; overload;

##### GetWhereSQL {#getwheresql-1 .unnumbered}

[\[dorm.adapter.Base.TBaseAdapter-GetWhereSQL\]]{#dorm.adapter.Base.TBaseAdapter-GetWhereSQL
label="dorm.adapter.Base.TBaseAdapter-GetWhereSQL"}

protected function GetWhereSQL(ACriteriaItem: ICriteriaItem;
AMappingTable: TMappingTable): string; overload;

##### EscapeString {#escapestring .unnumbered}

[\[dorm.adapter.Base.TBaseAdapter-EscapeString\]]{#dorm.adapter.Base.TBaseAdapter-EscapeString
label="dorm.adapter.Base.TBaseAdapter-EscapeString"}

protected function EscapeString(const Value: string): string; virtual;

function GetFieldMappingByAttribute(AttributeName: string;
AMappingTable: TMappingTable): TMappingField;

##### EscapeDate {#escapedate .unnumbered}

[\[dorm.adapter.Base.TBaseAdapter-EscapeDate\]]{#dorm.adapter.Base.TBaseAdapter-EscapeDate
label="dorm.adapter.Base.TBaseAdapter-EscapeDate"}

protected function EscapeDate(const Value: TDate): string; virtual;

##### EscapeDateTime {#escapedatetime .unnumbered}

[\[dorm.adapter.Base.TBaseAdapter-EscapeDateTime\]]{#dorm.adapter.Base.TBaseAdapter-EscapeDateTime
label="dorm.adapter.Base.TBaseAdapter-EscapeDateTime"}

protected function EscapeDateTime(const Value: TDate): string; virtual;

##### EscapeTime {#escapetime .unnumbered}

[\[dorm.adapter.Base.TBaseAdapter-EscapeTime\]]{#dorm.adapter.Base.TBaseAdapter-EscapeTime
label="dorm.adapter.Base.TBaseAdapter-EscapeTime"}

protected function EscapeTime(const Value: TTime): string; virtual;

##### GetBooleanValueAsString {#getbooleanvalueasstring .unnumbered}

[\[dorm.adapter.Base.TBaseAdapter-GetBooleanValueAsString\]]{#dorm.adapter.Base.TBaseAdapter-GetBooleanValueAsString
label="dorm.adapter.Base.TBaseAdapter-GetBooleanValueAsString"}

protected function GetBooleanValueAsString(Value: Boolean): string;
virtual;

##### ISODateTimeToString {#isodatetimetostring .unnumbered}

[\[dorm.adapter.Base.TBaseAdapter-ISODateTimeToString\]]{#dorm.adapter.Base.TBaseAdapter-ISODateTimeToString
label="dorm.adapter.Base.TBaseAdapter-ISODateTimeToString"}

protected class function ISODateTimeToString(ADateTime: TDateTime):
string;

iso related functions

##### ISODateToString {#isodatetostring .unnumbered}

[\[dorm.adapter.Base.TBaseAdapter-ISODateToString\]]{#dorm.adapter.Base.TBaseAdapter-ISODateToString
label="dorm.adapter.Base.TBaseAdapter-ISODateToString"}

protected class function ISODateToString(ADate: TDateTime): string;

##### ISOTimeToString {#isotimetostring .unnumbered}

[\[dorm.adapter.Base.TBaseAdapter-ISOTimeToString\]]{#dorm.adapter.Base.TBaseAdapter-ISOTimeToString
label="dorm.adapter.Base.TBaseAdapter-ISOTimeToString"}

protected class function ISOTimeToString(ATime: TTime): string;

##### ISOStrToDateTime {#isostrtodatetime .unnumbered}

[\[dorm.adapter.Base.TBaseAdapter-ISOStrToDateTime\]]{#dorm.adapter.Base.TBaseAdapter-ISOStrToDateTime
label="dorm.adapter.Base.TBaseAdapter-ISOStrToDateTime"}

protected class function ISOStrToDateTime(DateTimeAsString: string):
TDateTime;

##### ISOStrToDate {#isostrtodate .unnumbered}

[\[dorm.adapter.Base.TBaseAdapter-ISOStrToDate\]]{#dorm.adapter.Base.TBaseAdapter-ISOStrToDate
label="dorm.adapter.Base.TBaseAdapter-ISOStrToDate"}

protected class function ISOStrToDate(DateAsString: string): TDate;

##### ISOStrToTime {#isostrtotime .unnumbered}

[\[dorm.adapter.Base.TBaseAdapter-ISOStrToTime\]]{#dorm.adapter.Base.TBaseAdapter-ISOStrToTime
label="dorm.adapter.Base.TBaseAdapter-ISOStrToTime"}

protected class function ISOStrToTime(TimeAsString: string): TTime;

##### GetSelectSQL {#getselectsql .unnumbered}

[\[dorm.adapter.Base.TBaseAdapter-GetSelectSQL\]]{#dorm.adapter.Base.TBaseAdapter-GetSelectSQL
label="dorm.adapter.Base.TBaseAdapter-GetSelectSQL"}

public function GetSelectSQL(Criteria: ICriteria; AMappingTable:
TMappingTable) : string; overload; virtual;

##### GetSelectSQL {#getselectsql-1 .unnumbered}

[\[dorm.adapter.Base.TBaseAdapter-GetSelectSQL\]]{#dorm.adapter.Base.TBaseAdapter-GetSelectSQL
label="dorm.adapter.Base.TBaseAdapter-GetSelectSQL"}

public function GetSelectSQL(Criteria: ICustomCriteria): string;
overload;

##### GetCountSQL {#getcountsql .unnumbered}

[\[dorm.adapter.Base.TBaseAdapter-GetCountSQL\]]{#dorm.adapter.Base.TBaseAdapter-GetCountSQL
label="dorm.adapter.Base.TBaseAdapter-GetCountSQL"}

public function GetCountSQL(ACriteria: ICriteria; AMappingTable:
TMappingTable): string;

Unit dorm.adapter.DBExpress.Factory {#dorm.adapter.DBExpress.Factory}
===================================

Description
-----------

\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*
Copyright 2010-2016 Daniele Teti

Licensed under the Apache License, Version 2.0 (the \"License\"); you
may not use this file except in compliance with the License. You may
obtain a copy of the License at

<http://www.apache.org/licenses/LICENSE-2.0>

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an \"AS IS\" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.
\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*

Overview
--------

\[\\texttt{\\begin{ttfamily}TDBXFactory\\end{ttfamily} Class}\]

:   

Classes, Interfaces, Objects and Records
----------------------------------------

### **TDBXFactory Class** {#tdbxfactory-class .unnumbered}

### TDBXFactory Class {#tdbxfactory-class-1 .unnumbered}

[\[dorm.adapter.DBExpress.Factory.TDBXFactory\]]{#dorm.adapter.DBExpress.Factory.TDBXFactory
label="dorm.adapter.DBExpress.Factory.TDBXFactory"}

#### **Hierarchy** {#hierarchy-3 .unnumbered}

TDBXFactory $>$ TObject

#### **Properties** {#properties-1 .unnumbered}

[\[dorm.adapter.DBExpress.Factory.TDBXFactory-ConnectionProps\]]{#dorm.adapter.DBExpress.Factory.TDBXFactory-ConnectionProps
label="dorm.adapter.DBExpress.Factory.TDBXFactory-ConnectionProps"}

public property ConnectionProps: TDBXProperties read FConnectionProps;

#### **Fields** {#fields-1 .unnumbered}

[\[dorm.adapter.DBExpress.Factory.TDBXFactory-FDBXConnection\]]{#dorm.adapter.DBExpress.Factory.TDBXFactory-FDBXConnection
label="dorm.adapter.DBExpress.Factory.TDBXFactory-FDBXConnection"}

protected var FDBXConnection: TDBXConnection;

[\[dorm.adapter.DBExpress.Factory.TDBXFactory-FConnectionProps\]]{#dorm.adapter.DBExpress.Factory.TDBXFactory-FConnectionProps
label="dorm.adapter.DBExpress.Factory.TDBXFactory-FConnectionProps"}

protected FConnectionProps: TDBXProperties;

[\[dorm.adapter.DBExpress.Factory.TDBXFactory-FConnectionFactory\]]{#dorm.adapter.DBExpress.Factory.TDBXFactory-FConnectionFactory
label="dorm.adapter.DBExpress.Factory.TDBXFactory-FConnectionFactory"}

protected FConnectionFactory: TDBXConnectionFactory;

[\[dorm.adapter.DBExpress.Factory.TDBXFactory-database\_connection\_string\]]{#dorm.adapter.DBExpress.Factory.TDBXFactory-database_connection_string
label="dorm.adapter.DBExpress.Factory.TDBXFactory-database_connection_string"}

protected database\_connection\_string: string;

[\[dorm.adapter.DBExpress.Factory.TDBXFactory-username\]]{#dorm.adapter.DBExpress.Factory.TDBXFactory-username
label="dorm.adapter.DBExpress.Factory.TDBXFactory-username"}

protected username: string;

[\[dorm.adapter.DBExpress.Factory.TDBXFactory-password\]]{#dorm.adapter.DBExpress.Factory.TDBXFactory-password
label="dorm.adapter.DBExpress.Factory.TDBXFactory-password"}

protected password: string;

[\[dorm.adapter.DBExpress.Factory.TDBXFactory-hostname\]]{#dorm.adapter.DBExpress.Factory.TDBXFactory-hostname
label="dorm.adapter.DBExpress.Factory.TDBXFactory-hostname"}

protected hostname: string;

#### **Methods** {#methods-3 .unnumbered}

##### Create {#create-1 .unnumbered}

[\[dorm.adapter.DBExpress.Factory.TDBXFactory-Create\]]{#dorm.adapter.DBExpress.Factory.TDBXFactory-Create
label="dorm.adapter.DBExpress.Factory.TDBXFactory-Create"}

public constructor Create(const DBXLibraryName: String; const
DriverName: String; ConfigurationInfo: ISuperObject);

##### Destroy {#destroy-1 .unnumbered}

[\[dorm.adapter.DBExpress.Factory.TDBXFactory-Destroy\]]{#dorm.adapter.DBExpress.Factory.TDBXFactory-Destroy
label="dorm.adapter.DBExpress.Factory.TDBXFactory-Destroy"}

public destructor Destroy; override;

##### GetConnection {#getconnection .unnumbered}

[\[dorm.adapter.DBExpress.Factory.TDBXFactory-GetConnection\]]{#dorm.adapter.DBExpress.Factory.TDBXFactory-GetConnection
label="dorm.adapter.DBExpress.Factory.TDBXFactory-GetConnection"}

public function GetConnection: TDBXConnection;

##### Execute {#execute .unnumbered}

[\[dorm.adapter.DBExpress.Factory.TDBXFactory-Execute\]]{#dorm.adapter.DBExpress.Factory.TDBXFactory-Execute
label="dorm.adapter.DBExpress.Factory.TDBXFactory-Execute"}

public function Execute(ASQL: string): Int64; overload;

##### Execute {#execute-1 .unnumbered}

[\[dorm.adapter.DBExpress.Factory.TDBXFactory-Execute\]]{#dorm.adapter.DBExpress.Factory.TDBXFactory-Execute
label="dorm.adapter.DBExpress.Factory.TDBXFactory-Execute"}

public function Execute(ASQLCommand: TDBXCommand): Int64; overload;

##### ExecuteQuery {#executequery .unnumbered}

[\[dorm.adapter.DBExpress.Factory.TDBXFactory-ExecuteQuery\]]{#dorm.adapter.DBExpress.Factory.TDBXFactory-ExecuteQuery
label="dorm.adapter.DBExpress.Factory.TDBXFactory-ExecuteQuery"}

public function ExecuteQuery(ASQLCommand: TDBXCommand): TDBXReader;
overload;

##### Prepare {#prepare .unnumbered}

[\[dorm.adapter.DBExpress.Factory.TDBXFactory-Prepare\]]{#dorm.adapter.DBExpress.Factory.TDBXFactory-Prepare
label="dorm.adapter.DBExpress.Factory.TDBXFactory-Prepare"}

public function Prepare(ASQL: string): TDBXCommand;

Unit dorm.adapter.Firebird {#dorm.adapter.Firebird}
==========================

Description
-----------

\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*
Copyright 2010-2016 Daniele Teti

Licensed under the Apache License, Version 2.0 (the \"License\"); you
may not use this file except in compliance with the License. You may
obtain a copy of the License at

<http://www.apache.org/licenses/LICENSE-2.0>

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an \"AS IS\" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.
\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*

Overview
--------

\[\\texttt{\\begin{ttfamily}TFirebirdPersistStrategy\\end{ttfamily} Class}\]

:   

\[\\texttt{\\begin{ttfamily}TFirebirdTableSequence\\end{ttfamily} Class}\]

:   

Classes, Interfaces, Objects and Records
----------------------------------------

### **TFirebirdPersistStrategy Class** {#tfirebirdpersiststrategy-class .unnumbered}

### TFirebirdPersistStrategy Class {#tfirebirdpersiststrategy-class-1 .unnumbered}

[\[dorm.adapter.Firebird.TFirebirdPersistStrategy\]]{#dorm.adapter.Firebird.TFirebirdPersistStrategy
label="dorm.adapter.Firebird.TFirebirdPersistStrategy"}

#### **Hierarchy** {#hierarchy-4 .unnumbered}

TFirebirdPersistStrategy $>$

TBaseAdapter

([\[dorm.adapter.Base.TBaseAdapter\]](#dorm.adapter.Base.TBaseAdapter){reference-type="ref"
reference="dorm.adapter.Base.TBaseAdapter"}) $>$

TdormInterfacedObject

([\[dorm.Commons.TdormInterfacedObject\]](#dorm.Commons.TdormInterfacedObject){reference-type="ref"
reference="dorm.Commons.TdormInterfacedObject"}) $>$ TInterfacedObject

#### **Methods** {#methods-4 .unnumbered}

##### GenerateAndFillPrimaryKeyParam {#generateandfillprimarykeyparam .unnumbered}

[\[dorm.adapter.Firebird.TFirebirdPersistStrategy-GenerateAndFillPrimaryKeyParam\]]{#dorm.adapter.Firebird.TFirebirdPersistStrategy-GenerateAndFillPrimaryKeyParam
label="dorm.adapter.Firebird.TFirebirdPersistStrategy-GenerateAndFillPrimaryKeyParam"}

public function GenerateAndFillPrimaryKeyParam(PKParam: TDBXParameter;
const Entity: string): TValue; overload;

##### FillPrimaryKeyParam {#fillprimarykeyparam .unnumbered}

[\[dorm.adapter.Firebird.TFirebirdPersistStrategy-FillPrimaryKeyParam\]]{#dorm.adapter.Firebird.TFirebirdPersistStrategy-FillPrimaryKeyParam
label="dorm.adapter.Firebird.TFirebirdPersistStrategy-FillPrimaryKeyParam"}

public function FillPrimaryKeyParam(PKParam: TDBXParameter; const Value:
TValue): TValue;

##### EscapeString {#escapestring-1 .unnumbered}

[\[dorm.adapter.Firebird.TFirebirdPersistStrategy-EscapeString\]]{#dorm.adapter.Firebird.TFirebirdPersistStrategy-EscapeString
label="dorm.adapter.Firebird.TFirebirdPersistStrategy-EscapeString"}

public function EscapeString(const Value: string): string;

##### EscapeDate {#escapedate-1 .unnumbered}

[\[dorm.adapter.Firebird.TFirebirdPersistStrategy-EscapeDate\]]{#dorm.adapter.Firebird.TFirebirdPersistStrategy-EscapeDate
label="dorm.adapter.Firebird.TFirebirdPersistStrategy-EscapeDate"}

public function EscapeDate(const Value: TDate): string;

##### EscapeDateTime {#escapedatetime-1 .unnumbered}

[\[dorm.adapter.Firebird.TFirebirdPersistStrategy-EscapeDateTime\]]{#dorm.adapter.Firebird.TFirebirdPersistStrategy-EscapeDateTime
label="dorm.adapter.Firebird.TFirebirdPersistStrategy-EscapeDateTime"}

public function EscapeDateTime(const Value: TDate): string;

##### GetLastInsertOID {#getlastinsertoid .unnumbered}

[\[dorm.adapter.Firebird.TFirebirdPersistStrategy-GetLastInsertOID\]]{#dorm.adapter.Firebird.TFirebirdPersistStrategy-GetLastInsertOID
label="dorm.adapter.Firebird.TFirebirdPersistStrategy-GetLastInsertOID"}

public function GetLastInsertOID: TValue;

##### GetKeysGenerator {#getkeysgenerator .unnumbered}

[\[dorm.adapter.Firebird.TFirebirdPersistStrategy-GetKeysGenerator\]]{#dorm.adapter.Firebird.TFirebirdPersistStrategy-GetKeysGenerator
label="dorm.adapter.Firebird.TFirebirdPersistStrategy-GetKeysGenerator"}

public function GetKeysGenerator: IdormKeysGenerator;

##### Insert {#insert-1 .unnumbered}

[\[dorm.adapter.Firebird.TFirebirdPersistStrategy-Insert\]]{#dorm.adapter.Firebird.TFirebirdPersistStrategy-Insert
label="dorm.adapter.Firebird.TFirebirdPersistStrategy-Insert"}

public function Insert(ARttiType: TRttiType; AObject: TObject;
ATableName: string; AFieldsMapping: TMappingFieldList): TValue;

##### Update {#update-1 .unnumbered}

[\[dorm.adapter.Firebird.TFirebirdPersistStrategy-Update\]]{#dorm.adapter.Firebird.TFirebirdPersistStrategy-Update
label="dorm.adapter.Firebird.TFirebirdPersistStrategy-Update"}

public function Update(ARttiType: TRttiType; AObject: TObject;
ATableName: string; AMappingFields: TMappingFieldList): TValue;

##### Load {#load-8 .unnumbered}

[\[dorm.adapter.Firebird.TFirebirdPersistStrategy-Load\]]{#dorm.adapter.Firebird.TFirebirdPersistStrategy-Load
label="dorm.adapter.Firebird.TFirebirdPersistStrategy-Load"}

public function Load(ARttiType: TRttiType; ATableName: string;
AFieldsMapping: TMappingFieldList; const Value: TValue) : TObject;
overload;

##### List {#list .unnumbered}

[\[dorm.adapter.Firebird.TFirebirdPersistStrategy-List\]]{#dorm.adapter.Firebird.TFirebirdPersistStrategy-List
label="dorm.adapter.Firebird.TFirebirdPersistStrategy-List"}

public function List(ARttiType: TRttiType; ATableName: string;
AFieldsMapping: TMappingFieldList; AdormSearchCriteria:
IdormSearchCriteria): TObjectList$<$TObject$>$;

##### FillList {#filllist-2 .unnumbered}

[\[dorm.adapter.Firebird.TFirebirdPersistStrategy-FillList\]]{#dorm.adapter.Firebird.TFirebirdPersistStrategy-FillList
label="dorm.adapter.Firebird.TFirebirdPersistStrategy-FillList"}

public procedure FillList(AList: TObject; ARttiType: TRttiType;
ATableName: string; AFieldsMapping: TMappingFieldList;
AdormSearchCriteria: IdormSearchCriteria);

##### Delete {#delete-1 .unnumbered}

[\[dorm.adapter.Firebird.TFirebirdPersistStrategy-Delete\]]{#dorm.adapter.Firebird.TFirebirdPersistStrategy-Delete
label="dorm.adapter.Firebird.TFirebirdPersistStrategy-Delete"}

public function Delete(ARttiType: TRttiType; AObject: TObject;
ATableName: string; AMappingFields: TMappingFieldList): TObject;

##### DeleteAll {#deleteall-1 .unnumbered}

[\[dorm.adapter.Firebird.TFirebirdPersistStrategy-DeleteAll\]]{#dorm.adapter.Firebird.TFirebirdPersistStrategy-DeleteAll
label="dorm.adapter.Firebird.TFirebirdPersistStrategy-DeleteAll"}

public procedure DeleteAll(ATableName: string);

##### Count {#count-1 .unnumbered}

[\[dorm.adapter.Firebird.TFirebirdPersistStrategy-Count\]]{#dorm.adapter.Firebird.TFirebirdPersistStrategy-Count
label="dorm.adapter.Firebird.TFirebirdPersistStrategy-Count"}

public function Count(ATableName: string): Int64;

##### ConfigureStrategy {#configurestrategy .unnumbered}

[\[dorm.adapter.Firebird.TFirebirdPersistStrategy-ConfigureStrategy\]]{#dorm.adapter.Firebird.TFirebirdPersistStrategy-ConfigureStrategy
label="dorm.adapter.Firebird.TFirebirdPersistStrategy-ConfigureStrategy"}

public procedure ConfigureStrategy(ConfigurationInfo: ISuperObject);
virtual;

##### InitStrategy {#initstrategy .unnumbered}

[\[dorm.adapter.Firebird.TFirebirdPersistStrategy-InitStrategy\]]{#dorm.adapter.Firebird.TFirebirdPersistStrategy-InitStrategy
label="dorm.adapter.Firebird.TFirebirdPersistStrategy-InitStrategy"}

public procedure InitStrategy;

##### StartTransaction {#starttransaction-1 .unnumbered}

[\[dorm.adapter.Firebird.TFirebirdPersistStrategy-StartTransaction\]]{#dorm.adapter.Firebird.TFirebirdPersistStrategy-StartTransaction
label="dorm.adapter.Firebird.TFirebirdPersistStrategy-StartTransaction"}

public procedure StartTransaction;

##### Commit {#commit-1 .unnumbered}

[\[dorm.adapter.Firebird.TFirebirdPersistStrategy-Commit\]]{#dorm.adapter.Firebird.TFirebirdPersistStrategy-Commit
label="dorm.adapter.Firebird.TFirebirdPersistStrategy-Commit"}

public procedure Commit;

##### Rollback {#rollback-1 .unnumbered}

[\[dorm.adapter.Firebird.TFirebirdPersistStrategy-Rollback\]]{#dorm.adapter.Firebird.TFirebirdPersistStrategy-Rollback
label="dorm.adapter.Firebird.TFirebirdPersistStrategy-Rollback"}

public procedure Rollback;

##### InTransaction {#intransaction .unnumbered}

[\[dorm.adapter.Firebird.TFirebirdPersistStrategy-InTransaction\]]{#dorm.adapter.Firebird.TFirebirdPersistStrategy-InTransaction
label="dorm.adapter.Firebird.TFirebirdPersistStrategy-InTransaction"}

public function InTransaction: Boolean;

##### SetLogger {#setlogger .unnumbered}

[\[dorm.adapter.Firebird.TFirebirdPersistStrategy-SetLogger\]]{#dorm.adapter.Firebird.TFirebirdPersistStrategy-SetLogger
label="dorm.adapter.Firebird.TFirebirdPersistStrategy-SetLogger"}

public procedure SetLogger(ALogger: IdormLogger);

##### Destroy {#destroy-2 .unnumbered}

[\[dorm.adapter.Firebird.TFirebirdPersistStrategy-Destroy\]]{#dorm.adapter.Firebird.TFirebirdPersistStrategy-Destroy
label="dorm.adapter.Firebird.TFirebirdPersistStrategy-Destroy"}

public destructor Destroy; override;

##### register {#register .unnumbered}

[\[dorm.adapter.Firebird.TFirebirdPersistStrategy-register\]]{#dorm.adapter.Firebird.TFirebirdPersistStrategy-register
label="dorm.adapter.Firebird.TFirebirdPersistStrategy-register"}

public class procedure register;

##### IsNullKey {#isnullkey-1 .unnumbered}

[\[dorm.adapter.Firebird.TFirebirdPersistStrategy-IsNullKey\]]{#dorm.adapter.Firebird.TFirebirdPersistStrategy-IsNullKey
label="dorm.adapter.Firebird.TFirebirdPersistStrategy-IsNullKey"}

public function IsNullKey(const Value: TValue): Boolean;

##### GetNullKeyValue {#getnullkeyvalue .unnumbered}

[\[dorm.adapter.Firebird.TFirebirdPersistStrategy-GetNullKeyValue\]]{#dorm.adapter.Firebird.TFirebirdPersistStrategy-GetNullKeyValue
label="dorm.adapter.Firebird.TFirebirdPersistStrategy-GetNullKeyValue"}

public function GetNullKeyValue: TValue;

##### GetKeyType {#getkeytype .unnumbered}

[\[dorm.adapter.Firebird.TFirebirdPersistStrategy-GetKeyType\]]{#dorm.adapter.Firebird.TFirebirdPersistStrategy-GetKeyType
label="dorm.adapter.Firebird.TFirebirdPersistStrategy-GetKeyType"}

public function GetKeyType: TdormKeyType;

##### RawExecute {#rawexecute .unnumbered}

[\[dorm.adapter.Firebird.TFirebirdPersistStrategy-RawExecute\]]{#dorm.adapter.Firebird.TFirebirdPersistStrategy-RawExecute
label="dorm.adapter.Firebird.TFirebirdPersistStrategy-RawExecute"}

public function RawExecute(SQL: string): Int64;

##### ExecuteAndGetFirst {#executeandgetfirst .unnumbered}

[\[dorm.adapter.Firebird.TFirebirdPersistStrategy-ExecuteAndGetFirst\]]{#dorm.adapter.Firebird.TFirebirdPersistStrategy-ExecuteAndGetFirst
label="dorm.adapter.Firebird.TFirebirdPersistStrategy-ExecuteAndGetFirst"}

public function ExecuteAndGetFirst(SQL: string): Int64;

### **TFirebirdTableSequence Class** {#tfirebirdtablesequence-class .unnumbered}

### TFirebirdTableSequence Class {#tfirebirdtablesequence-class-1 .unnumbered}

[\[dorm.adapter.Firebird.TFirebirdTableSequence\]]{#dorm.adapter.Firebird.TFirebirdTableSequence
label="dorm.adapter.Firebird.TFirebirdTableSequence"}

#### **Hierarchy** {#hierarchy-5 .unnumbered}

TFirebirdTableSequence $>$

TdormInterfacedObject

([\[dorm.Commons.TdormInterfacedObject\]](#dorm.Commons.TdormInterfacedObject){reference-type="ref"
reference="dorm.Commons.TdormInterfacedObject"}) $>$ TInterfacedObject

#### **Methods** {#methods-5 .unnumbered}

##### NewStringKey {#newstringkey .unnumbered}

[\[dorm.adapter.Firebird.TFirebirdTableSequence-NewStringKey\]]{#dorm.adapter.Firebird.TFirebirdTableSequence-NewStringKey
label="dorm.adapter.Firebird.TFirebirdTableSequence-NewStringKey"}

public function NewStringKey(const Entity: string): string;

##### NewIntegerKey {#newintegerkey .unnumbered}

[\[dorm.adapter.Firebird.TFirebirdTableSequence-NewIntegerKey\]]{#dorm.adapter.Firebird.TFirebirdTableSequence-NewIntegerKey
label="dorm.adapter.Firebird.TFirebirdTableSequence-NewIntegerKey"}

public function NewIntegerKey(const Entity: string): UInt64;

##### SetPersistStrategy {#setpersiststrategy .unnumbered}

[\[dorm.adapter.Firebird.TFirebirdTableSequence-SetPersistStrategy\]]{#dorm.adapter.Firebird.TFirebirdTableSequence-SetPersistStrategy
label="dorm.adapter.Firebird.TFirebirdTableSequence-SetPersistStrategy"}

public procedure SetPersistStrategy(const PersistentStrategy :
IdormPersistStrategy);

##### RegisterClass {#registerclass .unnumbered}

[\[dorm.adapter.Firebird.TFirebirdTableSequence-RegisterClass\]]{#dorm.adapter.Firebird.TFirebirdTableSequence-RegisterClass
label="dorm.adapter.Firebird.TFirebirdTableSequence-RegisterClass"}

public class procedure RegisterClass;

Unit dorm.adapter.FireDAC.BaseAdapter {#dorm.adapter.FireDAC.BaseAdapter}
=====================================

Overview
--------

\[\\texttt{\\begin{ttfamily}TFireDACBaseAdapter\\end{ttfamily} Class}\]

:   

Classes, Interfaces, Objects and Records
----------------------------------------

### **TFireDACBaseAdapter Class** {#tfiredacbaseadapter-class .unnumbered}

### TFireDACBaseAdapter Class {#tfiredacbaseadapter-class-1 .unnumbered}

[\[dorm.adapter.FireDAC.BaseAdapter.TFireDACBaseAdapter\]]{#dorm.adapter.FireDAC.BaseAdapter.TFireDACBaseAdapter
label="dorm.adapter.FireDAC.BaseAdapter.TFireDACBaseAdapter"}

#### **Hierarchy** {#hierarchy-6 .unnumbered}

TFireDACBaseAdapter $>$

TBaseAdapter

([\[dorm.adapter.Base.TBaseAdapter\]](#dorm.adapter.Base.TBaseAdapter){reference-type="ref"
reference="dorm.adapter.Base.TBaseAdapter"}) $>$

TdormInterfacedObject

([\[dorm.Commons.TdormInterfacedObject\]](#dorm.Commons.TdormInterfacedObject){reference-type="ref"
reference="dorm.Commons.TdormInterfacedObject"}) $>$ TInterfacedObject

#### **Fields** {#fields-2 .unnumbered}

[\[dorm.adapter.FireDAC.BaseAdapter.TFireDACBaseAdapter-FFormatSettings\]]{#dorm.adapter.FireDAC.BaseAdapter.TFireDACBaseAdapter-FFormatSettings
label="dorm.adapter.FireDAC.BaseAdapter.TFireDACBaseAdapter-FFormatSettings"}

protected FFormatSettings: TFormatSettings;

[\[dorm.adapter.FireDAC.BaseAdapter.TFireDACBaseAdapter-FD\]]{#dorm.adapter.FireDAC.BaseAdapter.TFireDACBaseAdapter-FD
label="dorm.adapter.FireDAC.BaseAdapter.TFireDACBaseAdapter-FD"}

protected FD: TFireDACFacade;

[\[dorm.adapter.FireDAC.BaseAdapter.TFireDACBaseAdapter-FLogger\]]{#dorm.adapter.FireDAC.BaseAdapter.TFireDACBaseAdapter-FLogger
label="dorm.adapter.FireDAC.BaseAdapter.TFireDACBaseAdapter-FLogger"}

protected FLogger: IdormLogger;

#### **Methods** {#methods-6 .unnumbered}

##### InitFormatSettings {#initformatsettings .unnumbered}

[\[dorm.adapter.FireDAC.BaseAdapter.TFireDACBaseAdapter-InitFormatSettings\]]{#dorm.adapter.FireDAC.BaseAdapter.TFireDACBaseAdapter-InitFormatSettings
label="dorm.adapter.FireDAC.BaseAdapter.TFireDACBaseAdapter-InitFormatSettings"}

protected procedure InitFormatSettings;

##### CreateFireDACFacade {#createfiredacfacade .unnumbered}

[\[dorm.adapter.FireDAC.BaseAdapter.TFireDACBaseAdapter-CreateFireDACFacade\]]{#dorm.adapter.FireDAC.BaseAdapter.TFireDACBaseAdapter-CreateFireDACFacade
label="dorm.adapter.FireDAC.BaseAdapter.TFireDACBaseAdapter-CreateFireDACFacade"}

protected function CreateFireDACFacade(Conf: ISuperObject):
TFireDACFacade; virtual; abstract;

##### CreateObjectFromFireDACQuery {#createobjectfromfiredacquery .unnumbered}

[\[dorm.adapter.FireDAC.BaseAdapter.TFireDACBaseAdapter-CreateObjectFromFireDACQuery\]]{#dorm.adapter.FireDAC.BaseAdapter.TFireDACBaseAdapter-CreateObjectFromFireDACQuery
label="dorm.adapter.FireDAC.BaseAdapter.TFireDACBaseAdapter-CreateObjectFromFireDACQuery"}

protected function CreateObjectFromFireDACQuery(ARttiType: TRttiType;
AReader: TFDQuery; AMappingTable: TMappingTable): TObject;

##### LoadObjectFromFireDACReader {#loadobjectfromfiredacreader .unnumbered}

[\[dorm.adapter.FireDAC.BaseAdapter.TFireDACBaseAdapter-LoadObjectFromFireDACReader\]]{#dorm.adapter.FireDAC.BaseAdapter.TFireDACBaseAdapter-LoadObjectFromFireDACReader
label="dorm.adapter.FireDAC.BaseAdapter.TFireDACBaseAdapter-LoadObjectFromFireDACReader"}

protected procedure LoadObjectFromFireDACReader(AObject: TObject;
ARttiType: TRttiType; AReader: TFDQuery; AFieldsMapping:
TMappingFieldList);

##### GetLogger {#getlogger-1 .unnumbered}

[\[dorm.adapter.FireDAC.BaseAdapter.TFireDACBaseAdapter-GetLogger\]]{#dorm.adapter.FireDAC.BaseAdapter.TFireDACBaseAdapter-GetLogger
label="dorm.adapter.FireDAC.BaseAdapter.TFireDACBaseAdapter-GetLogger"}

protected function GetLogger: IdormLogger;

##### SetFireDACParameterValue {#setfiredacparametervalue .unnumbered}

[\[dorm.adapter.FireDAC.BaseAdapter.TFireDACBaseAdapter-SetFireDACParameterValue\]]{#dorm.adapter.FireDAC.BaseAdapter.TFireDACBaseAdapter-SetFireDACParameterValue
label="dorm.adapter.FireDAC.BaseAdapter.TFireDACBaseAdapter-SetFireDACParameterValue"}

protected procedure SetFireDACParameterValue(AFieldType: string;
AStatement: TFDQuery; ParameterIndex: Integer; AValue: TValue;
AIsNullable: boolean = False);

##### EscapeDateTime {#escapedatetime-2 .unnumbered}

[\[dorm.adapter.FireDAC.BaseAdapter.TFireDACBaseAdapter-EscapeDateTime\]]{#dorm.adapter.FireDAC.BaseAdapter.TFireDACBaseAdapter-EscapeDateTime
label="dorm.adapter.FireDAC.BaseAdapter.TFireDACBaseAdapter-EscapeDateTime"}

protected function EscapeDateTime(const Value: TDate): string; override;

##### GetLastInsertOID {#getlastinsertoid-1 .unnumbered}

[\[dorm.adapter.FireDAC.BaseAdapter.TFireDACBaseAdapter-GetLastInsertOID\]]{#dorm.adapter.FireDAC.BaseAdapter.TFireDACBaseAdapter-GetLastInsertOID
label="dorm.adapter.FireDAC.BaseAdapter.TFireDACBaseAdapter-GetLastInsertOID"}

public function GetLastInsertOID: TValue;

Start Method Interface IdormPersistStrategy

##### Insert {#insert-2 .unnumbered}

[\[dorm.adapter.FireDAC.BaseAdapter.TFireDACBaseAdapter-Insert\]]{#dorm.adapter.FireDAC.BaseAdapter.TFireDACBaseAdapter-Insert
label="dorm.adapter.FireDAC.BaseAdapter.TFireDACBaseAdapter-Insert"}

public function Insert(ARttiType: TRttiType; AObject: TObject;
AMappingTable: TMappingTable): TValue;

##### Update {#update-2 .unnumbered}

[\[dorm.adapter.FireDAC.BaseAdapter.TFireDACBaseAdapter-Update\]]{#dorm.adapter.FireDAC.BaseAdapter.TFireDACBaseAdapter-Update
label="dorm.adapter.FireDAC.BaseAdapter.TFireDACBaseAdapter-Update"}

public function Update(ARttiType: TRttiType; AObject: TObject;
AMappingTable: TMappingTable; ACurrentVersion: Int64): Int64;

##### Delete {#delete-2 .unnumbered}

[\[dorm.adapter.FireDAC.BaseAdapter.TFireDACBaseAdapter-Delete\]]{#dorm.adapter.FireDAC.BaseAdapter.TFireDACBaseAdapter-Delete
label="dorm.adapter.FireDAC.BaseAdapter.TFireDACBaseAdapter-Delete"}

public function Delete(ARttiType: TRttiType; AObject: TObject;
AMappingTable: TMappingTable; ACurrentVersion: Int64): Int64;

##### DeleteAll {#deleteall-2 .unnumbered}

[\[dorm.adapter.FireDAC.BaseAdapter.TFireDACBaseAdapter-DeleteAll\]]{#dorm.adapter.FireDAC.BaseAdapter.TFireDACBaseAdapter-DeleteAll
label="dorm.adapter.FireDAC.BaseAdapter.TFireDACBaseAdapter-DeleteAll"}

public procedure DeleteAll(AMappingTable: TMappingTable);

##### Count {#count-2 .unnumbered}

[\[dorm.adapter.FireDAC.BaseAdapter.TFireDACBaseAdapter-Count\]]{#dorm.adapter.FireDAC.BaseAdapter.TFireDACBaseAdapter-Count
label="dorm.adapter.FireDAC.BaseAdapter.TFireDACBaseAdapter-Count"}

public function Count(AMappingTable: TMappingTable): Int64;

##### Load {#load-9 .unnumbered}

[\[dorm.adapter.FireDAC.BaseAdapter.TFireDACBaseAdapter-Load\]]{#dorm.adapter.FireDAC.BaseAdapter.TFireDACBaseAdapter-Load
label="dorm.adapter.FireDAC.BaseAdapter.TFireDACBaseAdapter-Load"}

public function Load(ARttiType: TRttiType; AMappingTable: TMappingTable;
AMappingRelationField: TMappingField; const Value: TValue; AObject:
TObject): boolean; overload;

##### Load {#load-10 .unnumbered}

[\[dorm.adapter.FireDAC.BaseAdapter.TFireDACBaseAdapter-Load\]]{#dorm.adapter.FireDAC.BaseAdapter.TFireDACBaseAdapter-Load
label="dorm.adapter.FireDAC.BaseAdapter.TFireDACBaseAdapter-Load"}

public function Load(ARttiType: TRttiType; AMappingTable: TMappingTable;
const Value: TValue; AObject: TObject) : boolean; overload;

##### LoadList {#loadlist-4 .unnumbered}

[\[dorm.adapter.FireDAC.BaseAdapter.TFireDACBaseAdapter-LoadList\]]{#dorm.adapter.FireDAC.BaseAdapter.TFireDACBaseAdapter-LoadList
label="dorm.adapter.FireDAC.BaseAdapter.TFireDACBaseAdapter-LoadList"}

public procedure LoadList(AList: TObject; ARttiType: TRttiType;
AMappingTable: TMappingTable; ACriteria: ICriteria); overload;

##### ConfigureStrategy {#configurestrategy-1 .unnumbered}

[\[dorm.adapter.FireDAC.BaseAdapter.TFireDACBaseAdapter-ConfigureStrategy\]]{#dorm.adapter.FireDAC.BaseAdapter.TFireDACBaseAdapter-ConfigureStrategy
label="dorm.adapter.FireDAC.BaseAdapter.TFireDACBaseAdapter-ConfigureStrategy"}

public procedure ConfigureStrategy(ConfigurationInfo: ISuperObject);
virtual;

##### InitStrategy {#initstrategy-1 .unnumbered}

[\[dorm.adapter.FireDAC.BaseAdapter.TFireDACBaseAdapter-InitStrategy\]]{#dorm.adapter.FireDAC.BaseAdapter.TFireDACBaseAdapter-InitStrategy
label="dorm.adapter.FireDAC.BaseAdapter.TFireDACBaseAdapter-InitStrategy"}

public procedure InitStrategy;

##### StartTransaction {#starttransaction-2 .unnumbered}

[\[dorm.adapter.FireDAC.BaseAdapter.TFireDACBaseAdapter-StartTransaction\]]{#dorm.adapter.FireDAC.BaseAdapter.TFireDACBaseAdapter-StartTransaction
label="dorm.adapter.FireDAC.BaseAdapter.TFireDACBaseAdapter-StartTransaction"}

public procedure StartTransaction;

##### Commit {#commit-2 .unnumbered}

[\[dorm.adapter.FireDAC.BaseAdapter.TFireDACBaseAdapter-Commit\]]{#dorm.adapter.FireDAC.BaseAdapter.TFireDACBaseAdapter-Commit
label="dorm.adapter.FireDAC.BaseAdapter.TFireDACBaseAdapter-Commit"}

public procedure Commit;

##### Rollback {#rollback-2 .unnumbered}

[\[dorm.adapter.FireDAC.BaseAdapter.TFireDACBaseAdapter-Rollback\]]{#dorm.adapter.FireDAC.BaseAdapter.TFireDACBaseAdapter-Rollback
label="dorm.adapter.FireDAC.BaseAdapter.TFireDACBaseAdapter-Rollback"}

public procedure Rollback;

##### InTransaction {#intransaction-1 .unnumbered}

[\[dorm.adapter.FireDAC.BaseAdapter.TFireDACBaseAdapter-InTransaction\]]{#dorm.adapter.FireDAC.BaseAdapter.TFireDACBaseAdapter-InTransaction
label="dorm.adapter.FireDAC.BaseAdapter.TFireDACBaseAdapter-InTransaction"}

public function InTransaction: boolean;

##### SetLogger {#setlogger-1 .unnumbered}

[\[dorm.adapter.FireDAC.BaseAdapter.TFireDACBaseAdapter-SetLogger\]]{#dorm.adapter.FireDAC.BaseAdapter.TFireDACBaseAdapter-SetLogger
label="dorm.adapter.FireDAC.BaseAdapter.TFireDACBaseAdapter-SetLogger"}

public procedure SetLogger(ALogger: IdormLogger);

##### RawExecute {#rawexecute-1 .unnumbered}

[\[dorm.adapter.FireDAC.BaseAdapter.TFireDACBaseAdapter-RawExecute\]]{#dorm.adapter.FireDAC.BaseAdapter.TFireDACBaseAdapter-RawExecute
label="dorm.adapter.FireDAC.BaseAdapter.TFireDACBaseAdapter-RawExecute"}

public function RawExecute(SQL: string): Int64;

##### ExecuteAndGetFirst {#executeandgetfirst-1 .unnumbered}

[\[dorm.adapter.FireDAC.BaseAdapter.TFireDACBaseAdapter-ExecuteAndGetFirst\]]{#dorm.adapter.FireDAC.BaseAdapter.TFireDACBaseAdapter-ExecuteAndGetFirst
label="dorm.adapter.FireDAC.BaseAdapter.TFireDACBaseAdapter-ExecuteAndGetFirst"}

public function ExecuteAndGetFirst(SQL: string): Int64;

##### GetDatabaseBuilder {#getdatabasebuilder .unnumbered}

[\[dorm.adapter.FireDAC.BaseAdapter.TFireDACBaseAdapter-GetDatabaseBuilder\]]{#dorm.adapter.FireDAC.BaseAdapter.TFireDACBaseAdapter-GetDatabaseBuilder
label="dorm.adapter.FireDAC.BaseAdapter.TFireDACBaseAdapter-GetDatabaseBuilder"}

public function GetDatabaseBuilder(AEntities: TList$<$string$>$;
AMappings: ICacheMappingStrategy): IDataBaseBuilder;

##### ExecuteCommand {#executecommand-1 .unnumbered}

[\[dorm.adapter.FireDAC.BaseAdapter.TFireDACBaseAdapter-ExecuteCommand\]]{#dorm.adapter.FireDAC.BaseAdapter.TFireDACBaseAdapter-ExecuteCommand
label="dorm.adapter.FireDAC.BaseAdapter.TFireDACBaseAdapter-ExecuteCommand"}

public function ExecuteCommand(ACommand: IdormCommand): Int64;

##### Destroy {#destroy-3 .unnumbered}

[\[dorm.adapter.FireDAC.BaseAdapter.TFireDACBaseAdapter-Destroy\]]{#dorm.adapter.FireDAC.BaseAdapter.TFireDACBaseAdapter-Destroy
label="dorm.adapter.FireDAC.BaseAdapter.TFireDACBaseAdapter-Destroy"}

public destructor Destroy; override;

End Method Interface IdormPersistStrategy

##### register {#register-1 .unnumbered}

[\[dorm.adapter.FireDAC.BaseAdapter.TFireDACBaseAdapter-register\]]{#dorm.adapter.FireDAC.BaseAdapter.TFireDACBaseAdapter-register
label="dorm.adapter.FireDAC.BaseAdapter.TFireDACBaseAdapter-register"}

public class procedure register;

Unit dorm.adapter.FireDAC.Facade {#dorm.adapter.FireDAC.Facade}
================================

Description
-----------

\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*
Copyright 2010-2016 Daniele Teti

Licensed under the Apache License, Version 2.0 (the \"License\"); you
may not use this file except in compliance with the License. You may
obtain a copy of the License at

<http://www.apache.org/licenses/LICENSE-2.0>

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an \"AS IS\" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.

Contributor: Marco Mottadelli

28/10/2014 Marco Mottadelli - Manage empty string like null
\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*

Overview
--------

\[\\texttt{\\begin{ttfamily}TFireDACFacade\\end{ttfamily} Class}\]

:   

Classes, Interfaces, Objects and Records
----------------------------------------

### **TFireDACFacade Class** {#tfiredacfacade-class .unnumbered}

### TFireDACFacade Class {#tfiredacfacade-class-1 .unnumbered}

[\[dorm.adapter.FireDAC.Facade.TFireDACFacade\]]{#dorm.adapter.FireDAC.Facade.TFireDACFacade
label="dorm.adapter.FireDAC.Facade.TFireDACFacade"}

#### **Hierarchy** {#hierarchy-7 .unnumbered}

TFireDACFacade $>$ TObject

#### **Fields** {#fields-3 .unnumbered}

[\[dorm.adapter.FireDAC.Facade.TFireDACFacade-FConnectionString\]]{#dorm.adapter.FireDAC.Facade.TFireDACFacade-FConnectionString
label="dorm.adapter.FireDAC.Facade.TFireDACFacade-FConnectionString"}

protected FConnectionString: string;

[\[dorm.adapter.FireDAC.Facade.TFireDACFacade-FConnection\]]{#dorm.adapter.FireDAC.Facade.TFireDACFacade-FConnection
label="dorm.adapter.FireDAC.Facade.TFireDACFacade-FConnection"}

protected FConnection: TFDConnection;

[\[dorm.adapter.FireDAC.Facade.TFireDACFacade-FCurrentTransaction\]]{#dorm.adapter.FireDAC.Facade.TFireDACFacade-FCurrentTransaction
label="dorm.adapter.FireDAC.Facade.TFireDACFacade-FCurrentTransaction"}

protected FCurrentTransaction: TFDTransaction;

[\[dorm.adapter.FireDAC.Facade.TFireDACFacade-FDriverLink\]]{#dorm.adapter.FireDAC.Facade.TFireDACFacade-FDriverLink
label="dorm.adapter.FireDAC.Facade.TFireDACFacade-FDriverLink"}

protected FDriverLink: TFDPhysODBCBaseDriverLink;

#### **Methods** {#methods-7 .unnumbered}

##### NewCommand {#newcommand .unnumbered}

[\[dorm.adapter.FireDAC.Facade.TFireDACFacade-NewCommand\]]{#dorm.adapter.FireDAC.Facade.TFireDACFacade-NewCommand
label="dorm.adapter.FireDAC.Facade.TFireDACFacade-NewCommand"}

protected function NewCommand: TFDCommand;

##### SetConnectionParams {#setconnectionparams .unnumbered}

[\[dorm.adapter.FireDAC.Facade.TFireDACFacade-SetConnectionParams\]]{#dorm.adapter.FireDAC.Facade.TFireDACFacade-SetConnectionParams
label="dorm.adapter.FireDAC.Facade.TFireDACFacade-SetConnectionParams"}

protected procedure SetConnectionParams;

##### Create {#create-2 .unnumbered}

[\[dorm.adapter.FireDAC.Facade.TFireDACFacade-Create\]]{#dorm.adapter.FireDAC.Facade.TFireDACFacade-Create
label="dorm.adapter.FireDAC.Facade.TFireDACFacade-Create"}

public constructor Create(const AConnectionString: string; DriverLink:
TFDPhysODBCBaseDriverLink);

##### Destroy {#destroy-4 .unnumbered}

[\[dorm.adapter.FireDAC.Facade.TFireDACFacade-Destroy\]]{#dorm.adapter.FireDAC.Facade.TFireDACFacade-Destroy
label="dorm.adapter.FireDAC.Facade.TFireDACFacade-Destroy"}

public destructor Destroy; override;

##### StartTransaction {#starttransaction-3 .unnumbered}

[\[dorm.adapter.FireDAC.Facade.TFireDACFacade-StartTransaction\]]{#dorm.adapter.FireDAC.Facade.TFireDACFacade-StartTransaction
label="dorm.adapter.FireDAC.Facade.TFireDACFacade-StartTransaction"}

public procedure StartTransaction;

##### CommitTransaction {#committransaction .unnumbered}

[\[dorm.adapter.FireDAC.Facade.TFireDACFacade-CommitTransaction\]]{#dorm.adapter.FireDAC.Facade.TFireDACFacade-CommitTransaction
label="dorm.adapter.FireDAC.Facade.TFireDACFacade-CommitTransaction"}

public procedure CommitTransaction;

##### RollbackTransaction {#rollbacktransaction .unnumbered}

[\[dorm.adapter.FireDAC.Facade.TFireDACFacade-RollbackTransaction\]]{#dorm.adapter.FireDAC.Facade.TFireDACFacade-RollbackTransaction
label="dorm.adapter.FireDAC.Facade.TFireDACFacade-RollbackTransaction"}

public procedure RollbackTransaction;

##### GetConnection {#getconnection-1 .unnumbered}

[\[dorm.adapter.FireDAC.Facade.TFireDACFacade-GetConnection\]]{#dorm.adapter.FireDAC.Facade.TFireDACFacade-GetConnection
label="dorm.adapter.FireDAC.Facade.TFireDACFacade-GetConnection"}

public function GetConnection: TFDConnection;

##### GetCurrentTransaction {#getcurrenttransaction .unnumbered}

[\[dorm.adapter.FireDAC.Facade.TFireDACFacade-GetCurrentTransaction\]]{#dorm.adapter.FireDAC.Facade.TFireDACFacade-GetCurrentTransaction
label="dorm.adapter.FireDAC.Facade.TFireDACFacade-GetCurrentTransaction"}

public function GetCurrentTransaction: TFDTransaction;

##### NewQuery {#newquery .unnumbered}

[\[dorm.adapter.FireDAC.Facade.TFireDACFacade-NewQuery\]]{#dorm.adapter.FireDAC.Facade.TFireDACFacade-NewQuery
label="dorm.adapter.FireDAC.Facade.TFireDACFacade-NewQuery"}

public function NewQuery: TFDQuery;

##### Execute {#execute-2 .unnumbered}

[\[dorm.adapter.FireDAC.Facade.TFireDACFacade-Execute\]]{#dorm.adapter.FireDAC.Facade.TFireDACFacade-Execute
label="dorm.adapter.FireDAC.Facade.TFireDACFacade-Execute"}

public function Execute(ASQL: string): Int64; overload;

##### Execute {#execute-3 .unnumbered}

[\[dorm.adapter.FireDAC.Facade.TFireDACFacade-Execute\]]{#dorm.adapter.FireDAC.Facade.TFireDACFacade-Execute
label="dorm.adapter.FireDAC.Facade.TFireDACFacade-Execute"}

public function Execute(ASQLCommand: TFDCommand): Int64; overload;

##### Execute {#execute-4 .unnumbered}

[\[dorm.adapter.FireDAC.Facade.TFireDACFacade-Execute\]]{#dorm.adapter.FireDAC.Facade.TFireDACFacade-Execute
label="dorm.adapter.FireDAC.Facade.TFireDACFacade-Execute"}

public function Execute(ASQLQuery: TFDQuery): Int64; overload;

Unit dorm.adapter.FireDAC.SQLServer {#dorm.adapter.FireDAC.SQLServer}
===================================

Overview
--------

\[\\texttt{\\begin{ttfamily}TFireDACSQLServerPersistStrategy\\end{ttfamily} Class}\]

:   

Classes, Interfaces, Objects and Records
----------------------------------------

### **TFireDACSQLServerPersistStrategy Class** {#tfiredacsqlserverpersiststrategy-class .unnumbered}

### TFireDACSQLServerPersistStrategy Class {#tfiredacsqlserverpersiststrategy-class-1 .unnumbered}

[\[dorm.adapter.FireDAC.SQLServer.TFireDACSQLServerPersistStrategy\]]{#dorm.adapter.FireDAC.SQLServer.TFireDACSQLServerPersistStrategy
label="dorm.adapter.FireDAC.SQLServer.TFireDACSQLServerPersistStrategy"}

#### **Hierarchy** {#hierarchy-8 .unnumbered}

TFireDACSQLServerPersistStrategy $>$

TFireDACBaseAdapter

([\[dorm.adapter.FireDAC.BaseAdapter.TFireDACBaseAdapter\]](#dorm.adapter.FireDAC.BaseAdapter.TFireDACBaseAdapter){reference-type="ref"
reference="dorm.adapter.FireDAC.BaseAdapter.TFireDACBaseAdapter"}) $>$

TBaseAdapter

([\[dorm.adapter.Base.TBaseAdapter\]](#dorm.adapter.Base.TBaseAdapter){reference-type="ref"
reference="dorm.adapter.Base.TBaseAdapter"}) $>$

TdormInterfacedObject

([\[dorm.Commons.TdormInterfacedObject\]](#dorm.Commons.TdormInterfacedObject){reference-type="ref"
reference="dorm.Commons.TdormInterfacedObject"}) $>$ TInterfacedObject

#### **Methods** {#methods-8 .unnumbered}

##### GetBooleanValueAsString {#getbooleanvalueasstring-1 .unnumbered}

[\[dorm.adapter.FireDAC.SQLServer.TFireDACSQLServerPersistStrategy-GetBooleanValueAsString\]]{#dorm.adapter.FireDAC.SQLServer.TFireDACSQLServerPersistStrategy-GetBooleanValueAsString
label="dorm.adapter.FireDAC.SQLServer.TFireDACSQLServerPersistStrategy-GetBooleanValueAsString"}

protected function GetBooleanValueAsString(Value: Boolean): String;
override;

SqlServer does not support boolean field. So boolean value are mapped to
0 = false and 1 = true

##### Destroy {#destroy-5 .unnumbered}

[\[dorm.adapter.FireDAC.SQLServer.TFireDACSQLServerPersistStrategy-Destroy\]]{#dorm.adapter.FireDAC.SQLServer.TFireDACSQLServerPersistStrategy-Destroy
label="dorm.adapter.FireDAC.SQLServer.TFireDACSQLServerPersistStrategy-Destroy"}

public destructor Destroy; override;

##### CreateFireDACFacade {#createfiredacfacade-1 .unnumbered}

[\[dorm.adapter.FireDAC.SQLServer.TFireDACSQLServerPersistStrategy-CreateFireDACFacade\]]{#dorm.adapter.FireDAC.SQLServer.TFireDACSQLServerPersistStrategy-CreateFireDACFacade
label="dorm.adapter.FireDAC.SQLServer.TFireDACSQLServerPersistStrategy-CreateFireDACFacade"}

public function CreateFireDACFacade(Conf: ISuperObject): TFireDACFacade;
override;

##### register {#register-2 .unnumbered}

[\[dorm.adapter.FireDAC.SQLServer.TFireDACSQLServerPersistStrategy-register\]]{#dorm.adapter.FireDAC.SQLServer.TFireDACSQLServerPersistStrategy-register
label="dorm.adapter.FireDAC.SQLServer.TFireDACSQLServerPersistStrategy-register"}

public class procedure register;

Unit dorm.adapter.Interbase {#dorm.adapter.Interbase}
===========================

Description
-----------

\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*
Copyright 2010-2016 Daniele Teti

Licensed under the Apache License, Version 2.0 (the \"License\"); you
may not use this file except in compliance with the License. You may
obtain a copy of the License at

<http://www.apache.org/licenses/LICENSE-2.0>

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an \"AS IS\" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.
\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*

Overview
--------

\[\\texttt{\\begin{ttfamily}TInterbasePersistStrategy\\end{ttfamily} Class}\]

:   

\[\\texttt{\\begin{ttfamily}TInterbaseTableSequence\\end{ttfamily} Class}\]

:   

Classes, Interfaces, Objects and Records
----------------------------------------

### **TInterbasePersistStrategy Class** {#tinterbasepersiststrategy-class .unnumbered}

### TInterbasePersistStrategy Class {#tinterbasepersiststrategy-class-1 .unnumbered}

[\[dorm.adapter.Interbase.TInterbasePersistStrategy\]]{#dorm.adapter.Interbase.TInterbasePersistStrategy
label="dorm.adapter.Interbase.TInterbasePersistStrategy"}

#### **Hierarchy** {#hierarchy-9 .unnumbered}

TInterbasePersistStrategy $>$

TFirebirdPersistStrategy

([\[dorm.adapter.Firebird.TFirebirdPersistStrategy\]](#dorm.adapter.Firebird.TFirebirdPersistStrategy){reference-type="ref"
reference="dorm.adapter.Firebird.TFirebirdPersistStrategy"}) $>$

TBaseAdapter

([\[dorm.adapter.Base.TBaseAdapter\]](#dorm.adapter.Base.TBaseAdapter){reference-type="ref"
reference="dorm.adapter.Base.TBaseAdapter"}) $>$

TdormInterfacedObject

([\[dorm.Commons.TdormInterfacedObject\]](#dorm.Commons.TdormInterfacedObject){reference-type="ref"
reference="dorm.Commons.TdormInterfacedObject"}) $>$ TInterfacedObject

#### **Methods** {#methods-9 .unnumbered}

##### CreateDBXFactory {#createdbxfactory .unnumbered}

[\[dorm.adapter.Interbase.TInterbasePersistStrategy-CreateDBXFactory\]]{#dorm.adapter.Interbase.TInterbasePersistStrategy-CreateDBXFactory
label="dorm.adapter.Interbase.TInterbasePersistStrategy-CreateDBXFactory"}

protected function CreateDBXFactory(Conf: ISuperObject): TDBXFactory;
override;

### **TInterbaseTableSequence Class** {#tinterbasetablesequence-class .unnumbered}

### TInterbaseTableSequence Class {#tinterbasetablesequence-class-1 .unnumbered}

[\[dorm.adapter.Interbase.TInterbaseTableSequence\]]{#dorm.adapter.Interbase.TInterbaseTableSequence
label="dorm.adapter.Interbase.TInterbaseTableSequence"}

#### **Hierarchy** {#hierarchy-10 .unnumbered}

TInterbaseTableSequence $>$

TFirebirdTableSequence

([\[dorm.adapter.Firebird.TFirebirdTableSequence\]](#dorm.adapter.Firebird.TFirebirdTableSequence){reference-type="ref"
reference="dorm.adapter.Firebird.TFirebirdTableSequence"}) $>$

TdormInterfacedObject

([\[dorm.Commons.TdormInterfacedObject\]](#dorm.Commons.TdormInterfacedObject){reference-type="ref"
reference="dorm.Commons.TdormInterfacedObject"}) $>$ TInterfacedObject

Unit dorm.adapter.Sqlite3 {#dorm.adapter.Sqlite3}
=========================

Description
-----------

\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*
Copyright 2010-2016 Daniele Teti

Licensed under the Apache License, Version 2.0 (the \"License\"); you
may not use this file except in compliance with the License. You may
obtain a copy of the License at

<http://www.apache.org/licenses/LICENSE-2.0>

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an \"AS IS\" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.
\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*

Overview
--------

\[\\texttt{\\begin{ttfamily}TSqlite3PersistStrategy\\end{ttfamily} Class}\]

:   

Classes, Interfaces, Objects and Records
----------------------------------------

### **TSqlite3PersistStrategy Class** {#tsqlite3persiststrategy-class .unnumbered}

### TSqlite3PersistStrategy Class {#tsqlite3persiststrategy-class-1 .unnumbered}

[\[dorm.adapter.Sqlite3.TSqlite3PersistStrategy\]]{#dorm.adapter.Sqlite3.TSqlite3PersistStrategy
label="dorm.adapter.Sqlite3.TSqlite3PersistStrategy"}

#### **Hierarchy** {#hierarchy-11 .unnumbered}

TSqlite3PersistStrategy $>$

TBaseAdapter

([\[dorm.adapter.Base.TBaseAdapter\]](#dorm.adapter.Base.TBaseAdapter){reference-type="ref"
reference="dorm.adapter.Base.TBaseAdapter"}) $>$

TdormInterfacedObject

([\[dorm.Commons.TdormInterfacedObject\]](#dorm.Commons.TdormInterfacedObject){reference-type="ref"
reference="dorm.Commons.TdormInterfacedObject"}) $>$ TInterfacedObject

#### **Fields** {#fields-4 .unnumbered}

[\[dorm.adapter.Sqlite3.TSqlite3PersistStrategy-FFormatSettings\]]{#dorm.adapter.Sqlite3.TSqlite3PersistStrategy-FFormatSettings
label="dorm.adapter.Sqlite3.TSqlite3PersistStrategy-FFormatSettings"}

protected FFormatSettings: TFormatSettings;

[\[dorm.adapter.Sqlite3.TSqlite3PersistStrategy-DB\]]{#dorm.adapter.Sqlite3.TSqlite3PersistStrategy-DB
label="dorm.adapter.Sqlite3.TSqlite3PersistStrategy-DB"}

protected DB: TSQLiteDatabase;

[\[dorm.adapter.Sqlite3.TSqlite3PersistStrategy-FLogger\]]{#dorm.adapter.Sqlite3.TSqlite3PersistStrategy-FLogger
label="dorm.adapter.Sqlite3.TSqlite3PersistStrategy-FLogger"}

protected FLogger: IdormLogger;

[\[dorm.adapter.Sqlite3.TSqlite3PersistStrategy-FKeyType\]]{#dorm.adapter.Sqlite3.TSqlite3PersistStrategy-FKeyType
label="dorm.adapter.Sqlite3.TSqlite3PersistStrategy-FKeyType"}

protected FKeyType: TdormKeyType;

[\[dorm.adapter.Sqlite3.TSqlite3PersistStrategy-FNullKeyValue\]]{#dorm.adapter.Sqlite3.TSqlite3PersistStrategy-FNullKeyValue
label="dorm.adapter.Sqlite3.TSqlite3PersistStrategy-FNullKeyValue"}

protected FNullKeyValue: TValue;

[\[dorm.adapter.Sqlite3.TSqlite3PersistStrategy-FLastInsertOID\]]{#dorm.adapter.Sqlite3.TSqlite3PersistStrategy-FLastInsertOID
label="dorm.adapter.Sqlite3.TSqlite3PersistStrategy-FLastInsertOID"}

protected FLastInsertOID: TValue;

#### **Methods** {#methods-10 .unnumbered}

##### InitFormatSettings {#initformatsettings-1 .unnumbered}

[\[dorm.adapter.Sqlite3.TSqlite3PersistStrategy-InitFormatSettings\]]{#dorm.adapter.Sqlite3.TSqlite3PersistStrategy-InitFormatSettings
label="dorm.adapter.Sqlite3.TSqlite3PersistStrategy-InitFormatSettings"}

protected procedure InitFormatSettings;

##### CreateObjectFromSqliteTable {#createobjectfromsqlitetable .unnumbered}

[\[dorm.adapter.Sqlite3.TSqlite3PersistStrategy-CreateObjectFromSqliteTable\]]{#dorm.adapter.Sqlite3.TSqlite3PersistStrategy-CreateObjectFromSqliteTable
label="dorm.adapter.Sqlite3.TSqlite3PersistStrategy-CreateObjectFromSqliteTable"}

protected function CreateObjectFromSqliteTable(ARttiType: TRttiType;
AReader: TSqliteTable; AMappingTable: TMappingTable): TObject;

##### LoadObjectFromSqliteTable {#loadobjectfromsqlitetable .unnumbered}

[\[dorm.adapter.Sqlite3.TSqlite3PersistStrategy-LoadObjectFromSqliteTable\]]{#dorm.adapter.Sqlite3.TSqlite3PersistStrategy-LoadObjectFromSqliteTable
label="dorm.adapter.Sqlite3.TSqlite3PersistStrategy-LoadObjectFromSqliteTable"}

protected procedure LoadObjectFromSqliteTable(AObject: TObject;
ARttiType: TRttiType; AReader: TSqliteTable; AFieldsMapping:
TMappingFieldList);

##### GetLogger {#getlogger-2 .unnumbered}

[\[dorm.adapter.Sqlite3.TSqlite3PersistStrategy-GetLogger\]]{#dorm.adapter.Sqlite3.TSqlite3PersistStrategy-GetLogger
label="dorm.adapter.Sqlite3.TSqlite3PersistStrategy-GetLogger"}

protected function GetLogger: IdormLogger;

##### SetSqlite3ParameterValue {#setsqlite3parametervalue .unnumbered}

[\[dorm.adapter.Sqlite3.TSqlite3PersistStrategy-SetSqlite3ParameterValue\]]{#dorm.adapter.Sqlite3.TSqlite3PersistStrategy-SetSqlite3ParameterValue
label="dorm.adapter.Sqlite3.TSqlite3PersistStrategy-SetSqlite3ParameterValue"}

protected procedure SetSqlite3ParameterValue(ADB: TSQLiteDatabase;
aFieldType: string; aParameterName: String; aValue: TValue);

##### FillPrimaryKeyParam {#fillprimarykeyparam-1 .unnumbered}

[\[dorm.adapter.Sqlite3.TSqlite3PersistStrategy-FillPrimaryKeyParam\]]{#dorm.adapter.Sqlite3.TSqlite3PersistStrategy-FillPrimaryKeyParam
label="dorm.adapter.Sqlite3.TSqlite3PersistStrategy-FillPrimaryKeyParam"}

public function FillPrimaryKeyParam(ADB: TSQLiteDatabase; AParamName:
String; const Value: TValue) : TValue; overload;

##### EscapeString {#escapestring-2 .unnumbered}

[\[dorm.adapter.Sqlite3.TSqlite3PersistStrategy-EscapeString\]]{#dorm.adapter.Sqlite3.TSqlite3PersistStrategy-EscapeString
label="dorm.adapter.Sqlite3.TSqlite3PersistStrategy-EscapeString"}

public function EscapeString(const Value: String): String;

##### EscapeDate {#escapedate-2 .unnumbered}

[\[dorm.adapter.Sqlite3.TSqlite3PersistStrategy-EscapeDate\]]{#dorm.adapter.Sqlite3.TSqlite3PersistStrategy-EscapeDate
label="dorm.adapter.Sqlite3.TSqlite3PersistStrategy-EscapeDate"}

public function EscapeDate(const Value: TDate): String;

##### EscapeDateTime {#escapedatetime-3 .unnumbered}

[\[dorm.adapter.Sqlite3.TSqlite3PersistStrategy-EscapeDateTime\]]{#dorm.adapter.Sqlite3.TSqlite3PersistStrategy-EscapeDateTime
label="dorm.adapter.Sqlite3.TSqlite3PersistStrategy-EscapeDateTime"}

public function EscapeDateTime(const Value: TDate): String;

##### GetLastInsertOID {#getlastinsertoid-2 .unnumbered}

[\[dorm.adapter.Sqlite3.TSqlite3PersistStrategy-GetLastInsertOID\]]{#dorm.adapter.Sqlite3.TSqlite3PersistStrategy-GetLastInsertOID
label="dorm.adapter.Sqlite3.TSqlite3PersistStrategy-GetLastInsertOID"}

public function GetLastInsertOID: TValue;

##### GetKeysGenerator {#getkeysgenerator-1 .unnumbered}

[\[dorm.adapter.Sqlite3.TSqlite3PersistStrategy-GetKeysGenerator\]]{#dorm.adapter.Sqlite3.TSqlite3PersistStrategy-GetKeysGenerator
label="dorm.adapter.Sqlite3.TSqlite3PersistStrategy-GetKeysGenerator"}

public function GetKeysGenerator: IdormKeysGenerator;

##### Insert {#insert-3 .unnumbered}

[\[dorm.adapter.Sqlite3.TSqlite3PersistStrategy-Insert\]]{#dorm.adapter.Sqlite3.TSqlite3PersistStrategy-Insert
label="dorm.adapter.Sqlite3.TSqlite3PersistStrategy-Insert"}

public function Insert(ARttiType: TRttiType; AObject: TObject;
AMappingTable: TMappingTable): TValue;

##### Update {#update-3 .unnumbered}

[\[dorm.adapter.Sqlite3.TSqlite3PersistStrategy-Update\]]{#dorm.adapter.Sqlite3.TSqlite3PersistStrategy-Update
label="dorm.adapter.Sqlite3.TSqlite3PersistStrategy-Update"}

public function Update(ARttiType: TRttiType; AObject: TObject;
AMappingTable: TMappingTable; ACurrentVersion: Int64): Int64;

##### Delete {#delete-3 .unnumbered}

[\[dorm.adapter.Sqlite3.TSqlite3PersistStrategy-Delete\]]{#dorm.adapter.Sqlite3.TSqlite3PersistStrategy-Delete
label="dorm.adapter.Sqlite3.TSqlite3PersistStrategy-Delete"}

public function Delete(ARttiType: TRttiType; AObject: TObject;
AMappingTable: TMappingTable; ACurrentVersion: Int64): Int64;

##### DeleteAll {#deleteall-3 .unnumbered}

[\[dorm.adapter.Sqlite3.TSqlite3PersistStrategy-DeleteAll\]]{#dorm.adapter.Sqlite3.TSqlite3PersistStrategy-DeleteAll
label="dorm.adapter.Sqlite3.TSqlite3PersistStrategy-DeleteAll"}

public procedure DeleteAll(AMappingTable: TMappingTable);

##### Count {#count-3 .unnumbered}

[\[dorm.adapter.Sqlite3.TSqlite3PersistStrategy-Count\]]{#dorm.adapter.Sqlite3.TSqlite3PersistStrategy-Count
label="dorm.adapter.Sqlite3.TSqlite3PersistStrategy-Count"}

public function Count(AMappingTable: TMappingTable): Int64;

##### Load {#load-11 .unnumbered}

[\[dorm.adapter.Sqlite3.TSqlite3PersistStrategy-Load\]]{#dorm.adapter.Sqlite3.TSqlite3PersistStrategy-Load
label="dorm.adapter.Sqlite3.TSqlite3PersistStrategy-Load"}

public function Load(ARttiType: TRttiType; AMappingTable: TMappingTable;
const Value: TValue; AObject: TObject): Boolean; overload;

##### Load {#load-12 .unnumbered}

[\[dorm.adapter.Sqlite3.TSqlite3PersistStrategy-Load\]]{#dorm.adapter.Sqlite3.TSqlite3PersistStrategy-Load
label="dorm.adapter.Sqlite3.TSqlite3PersistStrategy-Load"}

public function Load(ARttiType: TRttiType; AMappingTable: TMappingTable;
AMappingRelationField: TMappingField; const Value: TValue; AObject:
TObject) : Boolean; overload;

##### List {#list-1 .unnumbered}

[\[dorm.adapter.Sqlite3.TSqlite3PersistStrategy-List\]]{#dorm.adapter.Sqlite3.TSqlite3PersistStrategy-List
label="dorm.adapter.Sqlite3.TSqlite3PersistStrategy-List"}

public function List(ARttiType: TRttiType; AMappingTable: TMappingTable;
ACriteria: ICriteria) : TObjectList$<$TObject$>$;

##### LoadList {#loadlist-5 .unnumbered}

[\[dorm.adapter.Sqlite3.TSqlite3PersistStrategy-LoadList\]]{#dorm.adapter.Sqlite3.TSqlite3PersistStrategy-LoadList
label="dorm.adapter.Sqlite3.TSqlite3PersistStrategy-LoadList"}

public procedure LoadList(AList: TObject; ARttiType: TRttiType;
AMappingTable: TMappingTable; ACriteria: ICriteria); overload;

##### ConfigureStrategy {#configurestrategy-2 .unnumbered}

[\[dorm.adapter.Sqlite3.TSqlite3PersistStrategy-ConfigureStrategy\]]{#dorm.adapter.Sqlite3.TSqlite3PersistStrategy-ConfigureStrategy
label="dorm.adapter.Sqlite3.TSqlite3PersistStrategy-ConfigureStrategy"}

public procedure ConfigureStrategy(ConfigurationInfo: ISuperObject);
virtual;

##### InitStrategy {#initstrategy-2 .unnumbered}

[\[dorm.adapter.Sqlite3.TSqlite3PersistStrategy-InitStrategy\]]{#dorm.adapter.Sqlite3.TSqlite3PersistStrategy-InitStrategy
label="dorm.adapter.Sqlite3.TSqlite3PersistStrategy-InitStrategy"}

public procedure InitStrategy;

##### StartTransaction {#starttransaction-4 .unnumbered}

[\[dorm.adapter.Sqlite3.TSqlite3PersistStrategy-StartTransaction\]]{#dorm.adapter.Sqlite3.TSqlite3PersistStrategy-StartTransaction
label="dorm.adapter.Sqlite3.TSqlite3PersistStrategy-StartTransaction"}

public procedure StartTransaction;

##### Commit {#commit-3 .unnumbered}

[\[dorm.adapter.Sqlite3.TSqlite3PersistStrategy-Commit\]]{#dorm.adapter.Sqlite3.TSqlite3PersistStrategy-Commit
label="dorm.adapter.Sqlite3.TSqlite3PersistStrategy-Commit"}

public procedure Commit;

##### Rollback {#rollback-3 .unnumbered}

[\[dorm.adapter.Sqlite3.TSqlite3PersistStrategy-Rollback\]]{#dorm.adapter.Sqlite3.TSqlite3PersistStrategy-Rollback
label="dorm.adapter.Sqlite3.TSqlite3PersistStrategy-Rollback"}

public procedure Rollback;

##### InTransaction {#intransaction-2 .unnumbered}

[\[dorm.adapter.Sqlite3.TSqlite3PersistStrategy-InTransaction\]]{#dorm.adapter.Sqlite3.TSqlite3PersistStrategy-InTransaction
label="dorm.adapter.Sqlite3.TSqlite3PersistStrategy-InTransaction"}

public function InTransaction: Boolean;

##### SetLogger {#setlogger-2 .unnumbered}

[\[dorm.adapter.Sqlite3.TSqlite3PersistStrategy-SetLogger\]]{#dorm.adapter.Sqlite3.TSqlite3PersistStrategy-SetLogger
label="dorm.adapter.Sqlite3.TSqlite3PersistStrategy-SetLogger"}

public procedure SetLogger(ALogger: IdormLogger);

##### Destroy {#destroy-6 .unnumbered}

[\[dorm.adapter.Sqlite3.TSqlite3PersistStrategy-Destroy\]]{#dorm.adapter.Sqlite3.TSqlite3PersistStrategy-Destroy
label="dorm.adapter.Sqlite3.TSqlite3PersistStrategy-Destroy"}

public destructor Destroy; override;

##### register {#register-3 .unnumbered}

[\[dorm.adapter.Sqlite3.TSqlite3PersistStrategy-register\]]{#dorm.adapter.Sqlite3.TSqlite3PersistStrategy-register
label="dorm.adapter.Sqlite3.TSqlite3PersistStrategy-register"}

public class procedure register;

##### IsNullKey {#isnullkey-2 .unnumbered}

[\[dorm.adapter.Sqlite3.TSqlite3PersistStrategy-IsNullKey\]]{#dorm.adapter.Sqlite3.TSqlite3PersistStrategy-IsNullKey
label="dorm.adapter.Sqlite3.TSqlite3PersistStrategy-IsNullKey"}

public function IsNullKey(const Value: TValue): Boolean;

##### GetNullKeyValue {#getnullkeyvalue-1 .unnumbered}

[\[dorm.adapter.Sqlite3.TSqlite3PersistStrategy-GetNullKeyValue\]]{#dorm.adapter.Sqlite3.TSqlite3PersistStrategy-GetNullKeyValue
label="dorm.adapter.Sqlite3.TSqlite3PersistStrategy-GetNullKeyValue"}

public function GetNullKeyValue: TValue;

##### GetKeyType {#getkeytype-1 .unnumbered}

[\[dorm.adapter.Sqlite3.TSqlite3PersistStrategy-GetKeyType\]]{#dorm.adapter.Sqlite3.TSqlite3PersistStrategy-GetKeyType
label="dorm.adapter.Sqlite3.TSqlite3PersistStrategy-GetKeyType"}

public function GetKeyType: TdormKeyType;

##### RawExecute {#rawexecute-2 .unnumbered}

[\[dorm.adapter.Sqlite3.TSqlite3PersistStrategy-RawExecute\]]{#dorm.adapter.Sqlite3.TSqlite3PersistStrategy-RawExecute
label="dorm.adapter.Sqlite3.TSqlite3PersistStrategy-RawExecute"}

public function RawExecute(SQL: string): Int64;

##### ExecuteAndGetFirst {#executeandgetfirst-2 .unnumbered}

[\[dorm.adapter.Sqlite3.TSqlite3PersistStrategy-ExecuteAndGetFirst\]]{#dorm.adapter.Sqlite3.TSqlite3PersistStrategy-ExecuteAndGetFirst
label="dorm.adapter.Sqlite3.TSqlite3PersistStrategy-ExecuteAndGetFirst"}

public function ExecuteAndGetFirst(SQL: string): Int64;

##### GetDatabaseBuilder {#getdatabasebuilder-1 .unnumbered}

[\[dorm.adapter.Sqlite3.TSqlite3PersistStrategy-GetDatabaseBuilder\]]{#dorm.adapter.Sqlite3.TSqlite3PersistStrategy-GetDatabaseBuilder
label="dorm.adapter.Sqlite3.TSqlite3PersistStrategy-GetDatabaseBuilder"}

public function GetDatabaseBuilder(AEntities: TList$<$String$>$;
AMappings: ICacheMappingStrategy) : IDataBaseBuilder;

##### ExecuteCommand {#executecommand-2 .unnumbered}

[\[dorm.adapter.Sqlite3.TSqlite3PersistStrategy-ExecuteCommand\]]{#dorm.adapter.Sqlite3.TSqlite3PersistStrategy-ExecuteCommand
label="dorm.adapter.Sqlite3.TSqlite3PersistStrategy-ExecuteCommand"}

public function ExecuteCommand(ACommand: IdormCommand): Int64;

Unit dorm.adapter.UIB.BaseAdapter {#dorm.adapter.UIB.BaseAdapter}
=================================

Overview
--------

\[\\texttt{\\begin{ttfamily}TUIBBaseAdapter\\end{ttfamily} Class}\]

:   

\[\\texttt{\\begin{ttfamily}TUIBBaseTableSequence\\end{ttfamily} Class}\]

:   

Classes, Interfaces, Objects and Records
----------------------------------------

### **TUIBBaseAdapter Class** {#tuibbaseadapter-class .unnumbered}

### TUIBBaseAdapter Class {#tuibbaseadapter-class-1 .unnumbered}

[\[dorm.adapter.UIB.BaseAdapter.TUIBBaseAdapter\]]{#dorm.adapter.UIB.BaseAdapter.TUIBBaseAdapter
label="dorm.adapter.UIB.BaseAdapter.TUIBBaseAdapter"}

#### **Hierarchy** {#hierarchy-12 .unnumbered}

TUIBBaseAdapter $>$

TBaseAdapter

([\[dorm.adapter.Base.TBaseAdapter\]](#dorm.adapter.Base.TBaseAdapter){reference-type="ref"
reference="dorm.adapter.Base.TBaseAdapter"}) $>$

TdormInterfacedObject

([\[dorm.Commons.TdormInterfacedObject\]](#dorm.Commons.TdormInterfacedObject){reference-type="ref"
reference="dorm.Commons.TdormInterfacedObject"}) $>$ TInterfacedObject

#### **Fields** {#fields-5 .unnumbered}

[\[dorm.adapter.UIB.BaseAdapter.TUIBBaseAdapter-FFormatSettings\]]{#dorm.adapter.UIB.BaseAdapter.TUIBBaseAdapter-FFormatSettings
label="dorm.adapter.UIB.BaseAdapter.TUIBBaseAdapter-FFormatSettings"}

protected FFormatSettings: TFormatSettings;

[\[dorm.adapter.UIB.BaseAdapter.TUIBBaseAdapter-FB\]]{#dorm.adapter.UIB.BaseAdapter.TUIBBaseAdapter-FB
label="dorm.adapter.UIB.BaseAdapter.TUIBBaseAdapter-FB"}

protected FB: TUIBFacade;

[\[dorm.adapter.UIB.BaseAdapter.TUIBBaseAdapter-FLogger\]]{#dorm.adapter.UIB.BaseAdapter.TUIBBaseAdapter-FLogger
label="dorm.adapter.UIB.BaseAdapter.TUIBBaseAdapter-FLogger"}

protected FLogger: IdormLogger;

[\[dorm.adapter.UIB.BaseAdapter.TUIBBaseAdapter-FKeysGeneratorClassName\]]{#dorm.adapter.UIB.BaseAdapter.TUIBBaseAdapter-FKeysGeneratorClassName
label="dorm.adapter.UIB.BaseAdapter.TUIBBaseAdapter-FKeysGeneratorClassName"}

protected FKeysGeneratorClassName: string;

[\[dorm.adapter.UIB.BaseAdapter.TUIBBaseAdapter-FKeysGenerator\]]{#dorm.adapter.UIB.BaseAdapter.TUIBBaseAdapter-FKeysGenerator
label="dorm.adapter.UIB.BaseAdapter.TUIBBaseAdapter-FKeysGenerator"}

protected FKeysGenerator: IdormKeysGenerator;

[\[dorm.adapter.UIB.BaseAdapter.TUIBBaseAdapter-FKeyType\]]{#dorm.adapter.UIB.BaseAdapter.TUIBBaseAdapter-FKeyType
label="dorm.adapter.UIB.BaseAdapter.TUIBBaseAdapter-FKeyType"}

protected FKeyType: TdormKeyType;

[\[dorm.adapter.UIB.BaseAdapter.TUIBBaseAdapter-FNullKeyValue\]]{#dorm.adapter.UIB.BaseAdapter.TUIBBaseAdapter-FNullKeyValue
label="dorm.adapter.UIB.BaseAdapter.TUIBBaseAdapter-FNullKeyValue"}

protected FNullKeyValue: TValue;

[\[dorm.adapter.UIB.BaseAdapter.TUIBBaseAdapter-FLastInsertOID\]]{#dorm.adapter.UIB.BaseAdapter.TUIBBaseAdapter-FLastInsertOID
label="dorm.adapter.UIB.BaseAdapter.TUIBBaseAdapter-FLastInsertOID"}

protected FLastInsertOID: TValue;

#### **Methods** {#methods-11 .unnumbered}

##### InitFormatSettings {#initformatsettings-2 .unnumbered}

[\[dorm.adapter.UIB.BaseAdapter.TUIBBaseAdapter-InitFormatSettings\]]{#dorm.adapter.UIB.BaseAdapter.TUIBBaseAdapter-InitFormatSettings
label="dorm.adapter.UIB.BaseAdapter.TUIBBaseAdapter-InitFormatSettings"}

protected procedure InitFormatSettings;

##### CreateUIBFacade {#createuibfacade .unnumbered}

[\[dorm.adapter.UIB.BaseAdapter.TUIBBaseAdapter-CreateUIBFacade\]]{#dorm.adapter.UIB.BaseAdapter.TUIBBaseAdapter-CreateUIBFacade
label="dorm.adapter.UIB.BaseAdapter.TUIBBaseAdapter-CreateUIBFacade"}

protected function CreateUIBFacade(Conf: ISuperObject): TUIBFacade;
virtual; abstract;

##### CreateObjectFromUIBQuery {#createobjectfromuibquery .unnumbered}

[\[dorm.adapter.UIB.BaseAdapter.TUIBBaseAdapter-CreateObjectFromUIBQuery\]]{#dorm.adapter.UIB.BaseAdapter.TUIBBaseAdapter-CreateObjectFromUIBQuery
label="dorm.adapter.UIB.BaseAdapter.TUIBBaseAdapter-CreateObjectFromUIBQuery"}

protected function CreateObjectFromUIBQuery(ARttiType: TRttiType;
AReader: TUIBQuery; AMappingTable: TMappingTable): TObject;

##### LoadObjectFromDBXReader {#loadobjectfromdbxreader .unnumbered}

[\[dorm.adapter.UIB.BaseAdapter.TUIBBaseAdapter-LoadObjectFromDBXReader\]]{#dorm.adapter.UIB.BaseAdapter.TUIBBaseAdapter-LoadObjectFromDBXReader
label="dorm.adapter.UIB.BaseAdapter.TUIBBaseAdapter-LoadObjectFromDBXReader"}

protected procedure LoadObjectFromDBXReader(AObject: TObject; ARttiType:
TRttiType; AReader: TUIBQuery; AFieldsMapping: TMappingFieldList);

##### GetLogger {#getlogger-3 .unnumbered}

[\[dorm.adapter.UIB.BaseAdapter.TUIBBaseAdapter-GetLogger\]]{#dorm.adapter.UIB.BaseAdapter.TUIBBaseAdapter-GetLogger
label="dorm.adapter.UIB.BaseAdapter.TUIBBaseAdapter-GetLogger"}

protected function GetLogger: IdormLogger;

##### SetUIBParameterValue {#setuibparametervalue .unnumbered}

[\[dorm.adapter.UIB.BaseAdapter.TUIBBaseAdapter-SetUIBParameterValue\]]{#dorm.adapter.UIB.BaseAdapter.TUIBBaseAdapter-SetUIBParameterValue
label="dorm.adapter.UIB.BaseAdapter.TUIBBaseAdapter-SetUIBParameterValue"}

protected procedure SetUIBParameterValue(AFieldType: string; AStatement:
TUIBStatement; ParameterIndex: Integer; AValue: TValue; IsNullable:
boolean);

##### CanBeConsideredAsNull {#canbeconsideredasnull .unnumbered}

[\[dorm.adapter.UIB.BaseAdapter.TUIBBaseAdapter-CanBeConsideredAsNull\]]{#dorm.adapter.UIB.BaseAdapter.TUIBBaseAdapter-CanBeConsideredAsNull
label="dorm.adapter.UIB.BaseAdapter.TUIBBaseAdapter-CanBeConsideredAsNull"}

protected function CanBeConsideredAsNull(const AValue: TValue): boolean;

##### GenerateAndFillPrimaryKeyParam {#generateandfillprimarykeyparam-1 .unnumbered}

[\[dorm.adapter.UIB.BaseAdapter.TUIBBaseAdapter-GenerateAndFillPrimaryKeyParam\]]{#dorm.adapter.UIB.BaseAdapter.TUIBBaseAdapter-GenerateAndFillPrimaryKeyParam
label="dorm.adapter.UIB.BaseAdapter.TUIBBaseAdapter-GenerateAndFillPrimaryKeyParam"}

public function GenerateAndFillPrimaryKeyParam(Query: TUIBStatement;
ParamIndex: Integer; const Entity: string): TValue; overload;

##### FillPrimaryKeyParam {#fillprimarykeyparam-2 .unnumbered}

[\[dorm.adapter.UIB.BaseAdapter.TUIBBaseAdapter-FillPrimaryKeyParam\]]{#dorm.adapter.UIB.BaseAdapter.TUIBBaseAdapter-FillPrimaryKeyParam
label="dorm.adapter.UIB.BaseAdapter.TUIBBaseAdapter-FillPrimaryKeyParam"}

public function FillPrimaryKeyParam(Query: TUIBStatement; ParamIndex:
Integer; const Value: TValue): TValue;

##### GetLastInsertOID {#getlastinsertoid-3 .unnumbered}

[\[dorm.adapter.UIB.BaseAdapter.TUIBBaseAdapter-GetLastInsertOID\]]{#dorm.adapter.UIB.BaseAdapter.TUIBBaseAdapter-GetLastInsertOID
label="dorm.adapter.UIB.BaseAdapter.TUIBBaseAdapter-GetLastInsertOID"}

public function GetLastInsertOID: TValue;

##### GetKeysGenerator {#getkeysgenerator-2 .unnumbered}

[\[dorm.adapter.UIB.BaseAdapter.TUIBBaseAdapter-GetKeysGenerator\]]{#dorm.adapter.UIB.BaseAdapter.TUIBBaseAdapter-GetKeysGenerator
label="dorm.adapter.UIB.BaseAdapter.TUIBBaseAdapter-GetKeysGenerator"}

public function GetKeysGenerator: IdormKeysGenerator;

##### Insert {#insert-4 .unnumbered}

[\[dorm.adapter.UIB.BaseAdapter.TUIBBaseAdapter-Insert\]]{#dorm.adapter.UIB.BaseAdapter.TUIBBaseAdapter-Insert
label="dorm.adapter.UIB.BaseAdapter.TUIBBaseAdapter-Insert"}

public function Insert(ARttiType: TRttiType; AObject: TObject;
AMappingTable: TMappingTable): TValue;

##### Update {#update-4 .unnumbered}

[\[dorm.adapter.UIB.BaseAdapter.TUIBBaseAdapter-Update\]]{#dorm.adapter.UIB.BaseAdapter.TUIBBaseAdapter-Update
label="dorm.adapter.UIB.BaseAdapter.TUIBBaseAdapter-Update"}

public function Update(ARttiType: TRttiType; AObject: TObject;
AMappingTable: TMappingTable; ACurrentVersion: Int64): Int64;

##### Delete {#delete-4 .unnumbered}

[\[dorm.adapter.UIB.BaseAdapter.TUIBBaseAdapter-Delete\]]{#dorm.adapter.UIB.BaseAdapter.TUIBBaseAdapter-Delete
label="dorm.adapter.UIB.BaseAdapter.TUIBBaseAdapter-Delete"}

public function Delete(ARttiType: TRttiType; AObject: TObject;
AMappingTable: TMappingTable; ACurrentVersion: Int64): Int64;

##### DeleteAll {#deleteall-4 .unnumbered}

[\[dorm.adapter.UIB.BaseAdapter.TUIBBaseAdapter-DeleteAll\]]{#dorm.adapter.UIB.BaseAdapter.TUIBBaseAdapter-DeleteAll
label="dorm.adapter.UIB.BaseAdapter.TUIBBaseAdapter-DeleteAll"}

public procedure DeleteAll(AMappingTable: TMappingTable);

##### Count {#count-4 .unnumbered}

[\[dorm.adapter.UIB.BaseAdapter.TUIBBaseAdapter-Count\]]{#dorm.adapter.UIB.BaseAdapter.TUIBBaseAdapter-Count
label="dorm.adapter.UIB.BaseAdapter.TUIBBaseAdapter-Count"}

public function Count(AMappingTable: TMappingTable): Int64;

##### Load {#load-13 .unnumbered}

[\[dorm.adapter.UIB.BaseAdapter.TUIBBaseAdapter-Load\]]{#dorm.adapter.UIB.BaseAdapter.TUIBBaseAdapter-Load
label="dorm.adapter.UIB.BaseAdapter.TUIBBaseAdapter-Load"}

public function Load(ARttiType: TRttiType; AMappingTable: TMappingTable;
AMappingRelationField: TMappingField; const Value: TValue; AObject:
TObject) : boolean; overload;

##### Load {#load-14 .unnumbered}

[\[dorm.adapter.UIB.BaseAdapter.TUIBBaseAdapter-Load\]]{#dorm.adapter.UIB.BaseAdapter.TUIBBaseAdapter-Load
label="dorm.adapter.UIB.BaseAdapter.TUIBBaseAdapter-Load"}

public function Load(ARttiType: TRttiType; AMappingTable: TMappingTable;
const Value: TValue; AObject: TObject): boolean; overload;

##### List {#list-2 .unnumbered}

[\[dorm.adapter.UIB.BaseAdapter.TUIBBaseAdapter-List\]]{#dorm.adapter.UIB.BaseAdapter.TUIBBaseAdapter-List
label="dorm.adapter.UIB.BaseAdapter.TUIBBaseAdapter-List"}

public function List(ARttiType: TRttiType; AMappingTable: TMappingTable;
ACriteria: ICriteria) : TObjectList$<$TObject$>$;

##### LoadList {#loadlist-6 .unnumbered}

[\[dorm.adapter.UIB.BaseAdapter.TUIBBaseAdapter-LoadList\]]{#dorm.adapter.UIB.BaseAdapter.TUIBBaseAdapter-LoadList
label="dorm.adapter.UIB.BaseAdapter.TUIBBaseAdapter-LoadList"}

public procedure LoadList(AList: TObject; ARttiType: TRttiType;
AMappingTable: TMappingTable; ACriteria: ICriteria); overload;

##### ConfigureStrategy {#configurestrategy-3 .unnumbered}

[\[dorm.adapter.UIB.BaseAdapter.TUIBBaseAdapter-ConfigureStrategy\]]{#dorm.adapter.UIB.BaseAdapter.TUIBBaseAdapter-ConfigureStrategy
label="dorm.adapter.UIB.BaseAdapter.TUIBBaseAdapter-ConfigureStrategy"}

public procedure ConfigureStrategy(ConfigurationInfo: ISuperObject);
virtual;

##### InitStrategy {#initstrategy-3 .unnumbered}

[\[dorm.adapter.UIB.BaseAdapter.TUIBBaseAdapter-InitStrategy\]]{#dorm.adapter.UIB.BaseAdapter.TUIBBaseAdapter-InitStrategy
label="dorm.adapter.UIB.BaseAdapter.TUIBBaseAdapter-InitStrategy"}

public procedure InitStrategy;

##### StartTransaction {#starttransaction-5 .unnumbered}

[\[dorm.adapter.UIB.BaseAdapter.TUIBBaseAdapter-StartTransaction\]]{#dorm.adapter.UIB.BaseAdapter.TUIBBaseAdapter-StartTransaction
label="dorm.adapter.UIB.BaseAdapter.TUIBBaseAdapter-StartTransaction"}

public procedure StartTransaction;

##### Commit {#commit-4 .unnumbered}

[\[dorm.adapter.UIB.BaseAdapter.TUIBBaseAdapter-Commit\]]{#dorm.adapter.UIB.BaseAdapter.TUIBBaseAdapter-Commit
label="dorm.adapter.UIB.BaseAdapter.TUIBBaseAdapter-Commit"}

public procedure Commit;

##### Rollback {#rollback-4 .unnumbered}

[\[dorm.adapter.UIB.BaseAdapter.TUIBBaseAdapter-Rollback\]]{#dorm.adapter.UIB.BaseAdapter.TUIBBaseAdapter-Rollback
label="dorm.adapter.UIB.BaseAdapter.TUIBBaseAdapter-Rollback"}

public procedure Rollback;

##### InTransaction {#intransaction-3 .unnumbered}

[\[dorm.adapter.UIB.BaseAdapter.TUIBBaseAdapter-InTransaction\]]{#dorm.adapter.UIB.BaseAdapter.TUIBBaseAdapter-InTransaction
label="dorm.adapter.UIB.BaseAdapter.TUIBBaseAdapter-InTransaction"}

public function InTransaction: boolean;

##### SetLogger {#setlogger-3 .unnumbered}

[\[dorm.adapter.UIB.BaseAdapter.TUIBBaseAdapter-SetLogger\]]{#dorm.adapter.UIB.BaseAdapter.TUIBBaseAdapter-SetLogger
label="dorm.adapter.UIB.BaseAdapter.TUIBBaseAdapter-SetLogger"}

public procedure SetLogger(ALogger: IdormLogger);

##### Destroy {#destroy-7 .unnumbered}

[\[dorm.adapter.UIB.BaseAdapter.TUIBBaseAdapter-Destroy\]]{#dorm.adapter.UIB.BaseAdapter.TUIBBaseAdapter-Destroy
label="dorm.adapter.UIB.BaseAdapter.TUIBBaseAdapter-Destroy"}

public destructor Destroy; override;

##### register {#register-4 .unnumbered}

[\[dorm.adapter.UIB.BaseAdapter.TUIBBaseAdapter-register\]]{#dorm.adapter.UIB.BaseAdapter.TUIBBaseAdapter-register
label="dorm.adapter.UIB.BaseAdapter.TUIBBaseAdapter-register"}

public class procedure register;

##### IsNullKey {#isnullkey-3 .unnumbered}

[\[dorm.adapter.UIB.BaseAdapter.TUIBBaseAdapter-IsNullKey\]]{#dorm.adapter.UIB.BaseAdapter.TUIBBaseAdapter-IsNullKey
label="dorm.adapter.UIB.BaseAdapter.TUIBBaseAdapter-IsNullKey"}

public function IsNullKey(const Value: TValue): boolean;

##### GetNullKeyValue {#getnullkeyvalue-2 .unnumbered}

[\[dorm.adapter.UIB.BaseAdapter.TUIBBaseAdapter-GetNullKeyValue\]]{#dorm.adapter.UIB.BaseAdapter.TUIBBaseAdapter-GetNullKeyValue
label="dorm.adapter.UIB.BaseAdapter.TUIBBaseAdapter-GetNullKeyValue"}

public function GetNullKeyValue: TValue;

##### GetKeyType {#getkeytype-2 .unnumbered}

[\[dorm.adapter.UIB.BaseAdapter.TUIBBaseAdapter-GetKeyType\]]{#dorm.adapter.UIB.BaseAdapter.TUIBBaseAdapter-GetKeyType
label="dorm.adapter.UIB.BaseAdapter.TUIBBaseAdapter-GetKeyType"}

public function GetKeyType: TdormKeyType;

##### RawExecute {#rawexecute-3 .unnumbered}

[\[dorm.adapter.UIB.BaseAdapter.TUIBBaseAdapter-RawExecute\]]{#dorm.adapter.UIB.BaseAdapter.TUIBBaseAdapter-RawExecute
label="dorm.adapter.UIB.BaseAdapter.TUIBBaseAdapter-RawExecute"}

public function RawExecute(SQL: string): Int64;

##### ExecuteAndGetFirst {#executeandgetfirst-3 .unnumbered}

[\[dorm.adapter.UIB.BaseAdapter.TUIBBaseAdapter-ExecuteAndGetFirst\]]{#dorm.adapter.UIB.BaseAdapter.TUIBBaseAdapter-ExecuteAndGetFirst
label="dorm.adapter.UIB.BaseAdapter.TUIBBaseAdapter-ExecuteAndGetFirst"}

public function ExecuteAndGetFirst(SQL: string): Int64;

##### GetDatabaseBuilder {#getdatabasebuilder-2 .unnumbered}

[\[dorm.adapter.UIB.BaseAdapter.TUIBBaseAdapter-GetDatabaseBuilder\]]{#dorm.adapter.UIB.BaseAdapter.TUIBBaseAdapter-GetDatabaseBuilder
label="dorm.adapter.UIB.BaseAdapter.TUIBBaseAdapter-GetDatabaseBuilder"}

public function GetDatabaseBuilder(AEntities: TList$<$string$>$;
AMappings: ICacheMappingStrategy) : IDataBaseBuilder;

##### ExecuteCommand {#executecommand-3 .unnumbered}

[\[dorm.adapter.UIB.BaseAdapter.TUIBBaseAdapter-ExecuteCommand\]]{#dorm.adapter.UIB.BaseAdapter.TUIBBaseAdapter-ExecuteCommand
label="dorm.adapter.UIB.BaseAdapter.TUIBBaseAdapter-ExecuteCommand"}

public function ExecuteCommand(ACommand: IdormCommand): Int64;

### **TUIBBaseTableSequence Class abstract** {#tuibbasetablesequence-class-abstract .unnumbered}

### TUIBBaseTableSequence Class abstract {#tuibbasetablesequence-class-abstract-1 .unnumbered}

[\[dorm.adapter.UIB.BaseAdapter.TUIBBaseTableSequence\]]{#dorm.adapter.UIB.BaseAdapter.TUIBBaseTableSequence
label="dorm.adapter.UIB.BaseAdapter.TUIBBaseTableSequence"}

#### **Hierarchy** {#hierarchy-13 .unnumbered}

TUIBBaseTableSequence $>$

TdormInterfacedObject

([\[dorm.Commons.TdormInterfacedObject\]](#dorm.Commons.TdormInterfacedObject){reference-type="ref"
reference="dorm.Commons.TdormInterfacedObject"}) $>$ TInterfacedObject

#### **Fields** {#fields-6 .unnumbered}

[\[dorm.adapter.UIB.BaseAdapter.TUIBBaseTableSequence-FPersistStrategy\]]{#dorm.adapter.UIB.BaseAdapter.TUIBBaseTableSequence-FPersistStrategy
label="dorm.adapter.UIB.BaseAdapter.TUIBBaseTableSequence-FPersistStrategy"}

protected FPersistStrategy: IdormPersistStrategy;

#### **Methods** {#methods-12 .unnumbered}

##### GetSequenceFormatTemplate {#getsequenceformattemplate .unnumbered}

[\[dorm.adapter.UIB.BaseAdapter.TUIBBaseTableSequence-GetSequenceFormatTemplate\]]{#dorm.adapter.UIB.BaseAdapter.TUIBBaseTableSequence-GetSequenceFormatTemplate
label="dorm.adapter.UIB.BaseAdapter.TUIBBaseTableSequence-GetSequenceFormatTemplate"}

protected function GetSequenceFormatTemplate: string; virtual; abstract;

##### NewStringKey {#newstringkey-1 .unnumbered}

[\[dorm.adapter.UIB.BaseAdapter.TUIBBaseTableSequence-NewStringKey\]]{#dorm.adapter.UIB.BaseAdapter.TUIBBaseTableSequence-NewStringKey
label="dorm.adapter.UIB.BaseAdapter.TUIBBaseTableSequence-NewStringKey"}

public function NewStringKey(const Entity: string): string;

##### NewIntegerKey {#newintegerkey-1 .unnumbered}

[\[dorm.adapter.UIB.BaseAdapter.TUIBBaseTableSequence-NewIntegerKey\]]{#dorm.adapter.UIB.BaseAdapter.TUIBBaseTableSequence-NewIntegerKey
label="dorm.adapter.UIB.BaseAdapter.TUIBBaseTableSequence-NewIntegerKey"}

public function NewIntegerKey(const Entity: string): UInt64;

##### SetPersistStrategy {#setpersiststrategy-1 .unnumbered}

[\[dorm.adapter.UIB.BaseAdapter.TUIBBaseTableSequence-SetPersistStrategy\]]{#dorm.adapter.UIB.BaseAdapter.TUIBBaseTableSequence-SetPersistStrategy
label="dorm.adapter.UIB.BaseAdapter.TUIBBaseTableSequence-SetPersistStrategy"}

public procedure SetPersistStrategy(const PersistentStrategy:
IdormPersistStrategy);

Unit dorm.adapter.UIB.Facade {#dorm.adapter.UIB.Facade}
============================

Description
-----------

\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*
Copyright 2010-2016 Daniele Teti

Licensed under the Apache License, Version 2.0 (the \"License\"); you
may not use this file except in compliance with the License. You may
obtain a copy of the License at

<http://www.apache.org/licenses/LICENSE-2.0>

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an \"AS IS\" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.
\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*

Overview
--------

\[\\texttt{\\begin{ttfamily}TUIBFacade\\end{ttfamily} Class}\]

:   

Classes, Interfaces, Objects and Records
----------------------------------------

### **TUIBFacade Class** {#tuibfacade-class .unnumbered}

### TUIBFacade Class {#tuibfacade-class-1 .unnumbered}

[\[dorm.adapter.UIB.Facade.TUIBFacade\]]{#dorm.adapter.UIB.Facade.TUIBFacade
label="dorm.adapter.UIB.Facade.TUIBFacade"}

#### **Hierarchy** {#hierarchy-14 .unnumbered}

TUIBFacade $>$ TObject

#### **Fields** {#fields-7 .unnumbered}

[\[dorm.adapter.UIB.Facade.TUIBFacade-FUIBDatabase\]]{#dorm.adapter.UIB.Facade.TUIBFacade-FUIBDatabase
label="dorm.adapter.UIB.Facade.TUIBFacade-FUIBDatabase"}

protected var FUIBDatabase: TUIBDatabase;

[\[dorm.adapter.UIB.Facade.TUIBFacade-FCurrentTransaction\]]{#dorm.adapter.UIB.Facade.TUIBFacade-FCurrentTransaction
label="dorm.adapter.UIB.Facade.TUIBFacade-FCurrentTransaction"}

protected FCurrentTransaction: TUIBTransaction;

[\[dorm.adapter.UIB.Facade.TUIBFacade-FDatabaseConnectionString\]]{#dorm.adapter.UIB.Facade.TUIBFacade-FDatabaseConnectionString
label="dorm.adapter.UIB.Facade.TUIBFacade-FDatabaseConnectionString"}

protected FDatabaseConnectionString: string;

[\[dorm.adapter.UIB.Facade.TUIBFacade-FUsername\]]{#dorm.adapter.UIB.Facade.TUIBFacade-FUsername
label="dorm.adapter.UIB.Facade.TUIBFacade-FUsername"}

protected FUsername: string;

[\[dorm.adapter.UIB.Facade.TUIBFacade-FPassword\]]{#dorm.adapter.UIB.Facade.TUIBFacade-FPassword
label="dorm.adapter.UIB.Facade.TUIBFacade-FPassword"}

protected FPassword: string;

[\[dorm.adapter.UIB.Facade.TUIBFacade-FLibraryName\]]{#dorm.adapter.UIB.Facade.TUIBFacade-FLibraryName
label="dorm.adapter.UIB.Facade.TUIBFacade-FLibraryName"}

protected FLibraryName: string;

#### **Methods** {#methods-13 .unnumbered}

##### NewStatement {#newstatement .unnumbered}

[\[dorm.adapter.UIB.Facade.TUIBFacade-NewStatement\]]{#dorm.adapter.UIB.Facade.TUIBFacade-NewStatement
label="dorm.adapter.UIB.Facade.TUIBFacade-NewStatement"}

protected function NewStatement: TUIBStatement;

##### NewQuery {#newquery-1 .unnumbered}

[\[dorm.adapter.UIB.Facade.TUIBFacade-NewQuery\]]{#dorm.adapter.UIB.Facade.TUIBFacade-NewQuery
label="dorm.adapter.UIB.Facade.TUIBFacade-NewQuery"}

protected function NewQuery: TUIBQuery;

##### GetCharsetFromString {#getcharsetfromstring .unnumbered}

[\[dorm.adapter.UIB.Facade.TUIBFacade-GetCharsetFromString\]]{#dorm.adapter.UIB.Facade.TUIBFacade-GetCharsetFromString
label="dorm.adapter.UIB.Facade.TUIBFacade-GetCharsetFromString"}

protected function GetCharsetFromString(const Charset: String):
TCharacterSet;

##### Create {#create-3 .unnumbered}

[\[dorm.adapter.UIB.Facade.TUIBFacade-Create\]]{#dorm.adapter.UIB.Facade.TUIBFacade-Create
label="dorm.adapter.UIB.Facade.TUIBFacade-Create"}

public constructor Create(const LibraryName: string; AUserName,
APassword, AConnectionString, ACharSet: string);

##### Destroy {#destroy-8 .unnumbered}

[\[dorm.adapter.UIB.Facade.TUIBFacade-Destroy\]]{#dorm.adapter.UIB.Facade.TUIBFacade-Destroy
label="dorm.adapter.UIB.Facade.TUIBFacade-Destroy"}

public destructor Destroy; override;

##### GetConnection {#getconnection-2 .unnumbered}

[\[dorm.adapter.UIB.Facade.TUIBFacade-GetConnection\]]{#dorm.adapter.UIB.Facade.TUIBFacade-GetConnection
label="dorm.adapter.UIB.Facade.TUIBFacade-GetConnection"}

public function GetConnection: TUIBDatabase;

##### GetCurrentTransaction {#getcurrenttransaction-1 .unnumbered}

[\[dorm.adapter.UIB.Facade.TUIBFacade-GetCurrentTransaction\]]{#dorm.adapter.UIB.Facade.TUIBFacade-GetCurrentTransaction
label="dorm.adapter.UIB.Facade.TUIBFacade-GetCurrentTransaction"}

public function GetCurrentTransaction: TUIBTransaction;

##### StartTransaction {#starttransaction-6 .unnumbered}

[\[dorm.adapter.UIB.Facade.TUIBFacade-StartTransaction\]]{#dorm.adapter.UIB.Facade.TUIBFacade-StartTransaction
label="dorm.adapter.UIB.Facade.TUIBFacade-StartTransaction"}

public procedure StartTransaction;

##### CommitTransaction {#committransaction-1 .unnumbered}

[\[dorm.adapter.UIB.Facade.TUIBFacade-CommitTransaction\]]{#dorm.adapter.UIB.Facade.TUIBFacade-CommitTransaction
label="dorm.adapter.UIB.Facade.TUIBFacade-CommitTransaction"}

public procedure CommitTransaction;

##### RollbackTransaction {#rollbacktransaction-1 .unnumbered}

[\[dorm.adapter.UIB.Facade.TUIBFacade-RollbackTransaction\]]{#dorm.adapter.UIB.Facade.TUIBFacade-RollbackTransaction
label="dorm.adapter.UIB.Facade.TUIBFacade-RollbackTransaction"}

public procedure RollbackTransaction;

##### Execute {#execute-5 .unnumbered}

[\[dorm.adapter.UIB.Facade.TUIBFacade-Execute\]]{#dorm.adapter.UIB.Facade.TUIBFacade-Execute
label="dorm.adapter.UIB.Facade.TUIBFacade-Execute"}

public function Execute(ASQL: string): Int64; overload;

##### Execute {#execute-6 .unnumbered}

[\[dorm.adapter.UIB.Facade.TUIBFacade-Execute\]]{#dorm.adapter.UIB.Facade.TUIBFacade-Execute
label="dorm.adapter.UIB.Facade.TUIBFacade-Execute"}

public function Execute(ASQLCommand: TUIBStatement): Int64; overload;

##### ExecuteQuery {#executequery-1 .unnumbered}

[\[dorm.adapter.UIB.Facade.TUIBFacade-ExecuteQuery\]]{#dorm.adapter.UIB.Facade.TUIBFacade-ExecuteQuery
label="dorm.adapter.UIB.Facade.TUIBFacade-ExecuteQuery"}

public function ExecuteQuery(ASQLCommand: TUIBQuery): TUIBQuery;
overload;

##### Prepare {#prepare-1 .unnumbered}

[\[dorm.adapter.UIB.Facade.TUIBFacade-Prepare\]]{#dorm.adapter.UIB.Facade.TUIBFacade-Prepare
label="dorm.adapter.UIB.Facade.TUIBFacade-Prepare"}

public function Prepare(ASQL: string): TUIBQuery;

Unit dorm.adapter.UIB.Firebird {#dorm.adapter.UIB.Firebird}
==============================

Overview
--------

\[\\texttt{\\begin{ttfamily}TUIBFirebirdPersistStrategy\\end{ttfamily} Class}\]

:   

\[\\texttt{\\begin{ttfamily}TUIBFirebirdTableSequence\\end{ttfamily} Class}\]

:   

\[\\texttt{\\begin{ttfamily}TUIBFirebirdTableGenerator\\end{ttfamily} Class}\]

:   

Classes, Interfaces, Objects and Records
----------------------------------------

### **TUIBFirebirdPersistStrategy Class** {#tuibfirebirdpersiststrategy-class .unnumbered}

### TUIBFirebirdPersistStrategy Class {#tuibfirebirdpersiststrategy-class-1 .unnumbered}

[\[dorm.adapter.UIB.Firebird.TUIBFirebirdPersistStrategy\]]{#dorm.adapter.UIB.Firebird.TUIBFirebirdPersistStrategy
label="dorm.adapter.UIB.Firebird.TUIBFirebirdPersistStrategy"}

#### **Hierarchy** {#hierarchy-15 .unnumbered}

TUIBFirebirdPersistStrategy $>$

TUIBBaseAdapter

([\[dorm.adapter.UIB.BaseAdapter.TUIBBaseAdapter\]](#dorm.adapter.UIB.BaseAdapter.TUIBBaseAdapter){reference-type="ref"
reference="dorm.adapter.UIB.BaseAdapter.TUIBBaseAdapter"}) $>$

TBaseAdapter

([\[dorm.adapter.Base.TBaseAdapter\]](#dorm.adapter.Base.TBaseAdapter){reference-type="ref"
reference="dorm.adapter.Base.TBaseAdapter"}) $>$

TdormInterfacedObject

([\[dorm.Commons.TdormInterfacedObject\]](#dorm.Commons.TdormInterfacedObject){reference-type="ref"
reference="dorm.Commons.TdormInterfacedObject"}) $>$ TInterfacedObject

#### **Methods** {#methods-14 .unnumbered}

##### GetBooleanValueAsString {#getbooleanvalueasstring-2 .unnumbered}

[\[dorm.adapter.UIB.Firebird.TUIBFirebirdPersistStrategy-GetBooleanValueAsString\]]{#dorm.adapter.UIB.Firebird.TUIBFirebirdPersistStrategy-GetBooleanValueAsString
label="dorm.adapter.UIB.Firebird.TUIBFirebirdPersistStrategy-GetBooleanValueAsString"}

protected function GetBooleanValueAsString(Value: Boolean): String;
override;

firebird does not support boolean field. So boolean value are mapped to
0 = false and 1 = true

##### CreateUIBFacade {#createuibfacade-1 .unnumbered}

[\[dorm.adapter.UIB.Firebird.TUIBFirebirdPersistStrategy-CreateUIBFacade\]]{#dorm.adapter.UIB.Firebird.TUIBFirebirdPersistStrategy-CreateUIBFacade
label="dorm.adapter.UIB.Firebird.TUIBFirebirdPersistStrategy-CreateUIBFacade"}

public function CreateUIBFacade(Conf: ISuperObject): TUIBFacade;
override;

##### register {#register-5 .unnumbered}

[\[dorm.adapter.UIB.Firebird.TUIBFirebirdPersistStrategy-register\]]{#dorm.adapter.UIB.Firebird.TUIBFirebirdPersistStrategy-register
label="dorm.adapter.UIB.Firebird.TUIBFirebirdPersistStrategy-register"}

public class procedure register;

### **TUIBFirebirdTableSequence Class** {#tuibfirebirdtablesequence-class .unnumbered}

### TUIBFirebirdTableSequence Class {#tuibfirebirdtablesequence-class-1 .unnumbered}

[\[dorm.adapter.UIB.Firebird.TUIBFirebirdTableSequence\]]{#dorm.adapter.UIB.Firebird.TUIBFirebirdTableSequence
label="dorm.adapter.UIB.Firebird.TUIBFirebirdTableSequence"}

#### **Hierarchy** {#hierarchy-16 .unnumbered}

TUIBFirebirdTableSequence $>$

TUIBBaseTableSequence

([\[dorm.adapter.UIB.BaseAdapter.TUIBBaseTableSequence\]](#dorm.adapter.UIB.BaseAdapter.TUIBBaseTableSequence){reference-type="ref"
reference="dorm.adapter.UIB.BaseAdapter.TUIBBaseTableSequence"}) $>$

TdormInterfacedObject

([\[dorm.Commons.TdormInterfacedObject\]](#dorm.Commons.TdormInterfacedObject){reference-type="ref"
reference="dorm.Commons.TdormInterfacedObject"}) $>$ TInterfacedObject

#### **Methods** {#methods-15 .unnumbered}

##### GetSequenceFormatTemplate {#getsequenceformattemplate-1 .unnumbered}

[\[dorm.adapter.UIB.Firebird.TUIBFirebirdTableSequence-GetSequenceFormatTemplate\]]{#dorm.adapter.UIB.Firebird.TUIBFirebirdTableSequence-GetSequenceFormatTemplate
label="dorm.adapter.UIB.Firebird.TUIBFirebirdTableSequence-GetSequenceFormatTemplate"}

protected function GetSequenceFormatTemplate: String; override;

##### register {#register-6 .unnumbered}

[\[dorm.adapter.UIB.Firebird.TUIBFirebirdTableSequence-register\]]{#dorm.adapter.UIB.Firebird.TUIBFirebirdTableSequence-register
label="dorm.adapter.UIB.Firebird.TUIBFirebirdTableSequence-register"}

public class procedure register;

### **TUIBFirebirdTableGenerator Class** {#tuibfirebirdtablegenerator-class .unnumbered}

### TUIBFirebirdTableGenerator Class {#tuibfirebirdtablegenerator-class-1 .unnumbered}

[\[dorm.adapter.UIB.Firebird.TUIBFirebirdTableGenerator\]]{#dorm.adapter.UIB.Firebird.TUIBFirebirdTableGenerator
label="dorm.adapter.UIB.Firebird.TUIBFirebirdTableGenerator"}

#### **Hierarchy** {#hierarchy-17 .unnumbered}

TUIBFirebirdTableGenerator $>$

TUIBBaseTableSequence

([\[dorm.adapter.UIB.BaseAdapter.TUIBBaseTableSequence\]](#dorm.adapter.UIB.BaseAdapter.TUIBBaseTableSequence){reference-type="ref"
reference="dorm.adapter.UIB.BaseAdapter.TUIBBaseTableSequence"}) $>$

TdormInterfacedObject

([\[dorm.Commons.TdormInterfacedObject\]](#dorm.Commons.TdormInterfacedObject){reference-type="ref"
reference="dorm.Commons.TdormInterfacedObject"}) $>$ TInterfacedObject

#### **Methods** {#methods-16 .unnumbered}

##### GetSequenceFormatTemplate {#getsequenceformattemplate-2 .unnumbered}

[\[dorm.adapter.UIB.Firebird.TUIBFirebirdTableGenerator-GetSequenceFormatTemplate\]]{#dorm.adapter.UIB.Firebird.TUIBFirebirdTableGenerator-GetSequenceFormatTemplate
label="dorm.adapter.UIB.Firebird.TUIBFirebirdTableGenerator-GetSequenceFormatTemplate"}

protected function GetSequenceFormatTemplate: String; override;

##### register {#register-7 .unnumbered}

[\[dorm.adapter.UIB.Firebird.TUIBFirebirdTableGenerator-register\]]{#dorm.adapter.UIB.Firebird.TUIBFirebirdTableGenerator-register
label="dorm.adapter.UIB.Firebird.TUIBFirebirdTableGenerator-register"}

public class procedure register;

Unit dorm.adapter.UIB.Interbase {#dorm.adapter.UIB.Interbase}
===============================

Overview
--------

\[\\texttt{\\begin{ttfamily}TUIBInterbasePersistStrategy\\end{ttfamily} Class}\]

:   

\[\\texttt{\\begin{ttfamily}TUIBInterbaseTableSequence\\end{ttfamily} Class}\]

:   

\[\\texttt{\\begin{ttfamily}TUIBInterbaseTableGenerator\\end{ttfamily} Class}\]

:   

Classes, Interfaces, Objects and Records
----------------------------------------

### **TUIBInterbasePersistStrategy Class** {#tuibinterbasepersiststrategy-class .unnumbered}

### TUIBInterbasePersistStrategy Class {#tuibinterbasepersiststrategy-class-1 .unnumbered}

[\[dorm.adapter.UIB.Interbase.TUIBInterbasePersistStrategy\]]{#dorm.adapter.UIB.Interbase.TUIBInterbasePersistStrategy
label="dorm.adapter.UIB.Interbase.TUIBInterbasePersistStrategy"}

#### **Hierarchy** {#hierarchy-18 .unnumbered}

TUIBInterbasePersistStrategy $>$

TUIBBaseAdapter

([\[dorm.adapter.UIB.BaseAdapter.TUIBBaseAdapter\]](#dorm.adapter.UIB.BaseAdapter.TUIBBaseAdapter){reference-type="ref"
reference="dorm.adapter.UIB.BaseAdapter.TUIBBaseAdapter"}) $>$

TBaseAdapter

([\[dorm.adapter.Base.TBaseAdapter\]](#dorm.adapter.Base.TBaseAdapter){reference-type="ref"
reference="dorm.adapter.Base.TBaseAdapter"}) $>$

TdormInterfacedObject

([\[dorm.Commons.TdormInterfacedObject\]](#dorm.Commons.TdormInterfacedObject){reference-type="ref"
reference="dorm.Commons.TdormInterfacedObject"}) $>$ TInterfacedObject

#### **Methods** {#methods-17 .unnumbered}

##### CreateUIBFacade {#createuibfacade-2 .unnumbered}

[\[dorm.adapter.UIB.Interbase.TUIBInterbasePersistStrategy-CreateUIBFacade\]]{#dorm.adapter.UIB.Interbase.TUIBInterbasePersistStrategy-CreateUIBFacade
label="dorm.adapter.UIB.Interbase.TUIBInterbasePersistStrategy-CreateUIBFacade"}

public function CreateUIBFacade(Conf: ISuperObject): TUIBFacade;
override;

##### register {#register-8 .unnumbered}

[\[dorm.adapter.UIB.Interbase.TUIBInterbasePersistStrategy-register\]]{#dorm.adapter.UIB.Interbase.TUIBInterbasePersistStrategy-register
label="dorm.adapter.UIB.Interbase.TUIBInterbasePersistStrategy-register"}

public class procedure register;

### **TUIBInterbaseTableSequence Class** {#tuibinterbasetablesequence-class .unnumbered}

### TUIBInterbaseTableSequence Class {#tuibinterbasetablesequence-class-1 .unnumbered}

[\[dorm.adapter.UIB.Interbase.TUIBInterbaseTableSequence\]]{#dorm.adapter.UIB.Interbase.TUIBInterbaseTableSequence
label="dorm.adapter.UIB.Interbase.TUIBInterbaseTableSequence"}

#### **Hierarchy** {#hierarchy-19 .unnumbered}

TUIBInterbaseTableSequence $>$

TUIBBaseTableSequence

([\[dorm.adapter.UIB.BaseAdapter.TUIBBaseTableSequence\]](#dorm.adapter.UIB.BaseAdapter.TUIBBaseTableSequence){reference-type="ref"
reference="dorm.adapter.UIB.BaseAdapter.TUIBBaseTableSequence"}) $>$

TdormInterfacedObject

([\[dorm.Commons.TdormInterfacedObject\]](#dorm.Commons.TdormInterfacedObject){reference-type="ref"
reference="dorm.Commons.TdormInterfacedObject"}) $>$ TInterfacedObject

#### **Methods** {#methods-18 .unnumbered}

##### GetSequenceFormatTemplate {#getsequenceformattemplate-3 .unnumbered}

[\[dorm.adapter.UIB.Interbase.TUIBInterbaseTableSequence-GetSequenceFormatTemplate\]]{#dorm.adapter.UIB.Interbase.TUIBInterbaseTableSequence-GetSequenceFormatTemplate
label="dorm.adapter.UIB.Interbase.TUIBInterbaseTableSequence-GetSequenceFormatTemplate"}

protected function GetSequenceFormatTemplate: String; override;

##### register {#register-9 .unnumbered}

[\[dorm.adapter.UIB.Interbase.TUIBInterbaseTableSequence-register\]]{#dorm.adapter.UIB.Interbase.TUIBInterbaseTableSequence-register
label="dorm.adapter.UIB.Interbase.TUIBInterbaseTableSequence-register"}

public class procedure register;

### **TUIBInterbaseTableGenerator Class** {#tuibinterbasetablegenerator-class .unnumbered}

### TUIBInterbaseTableGenerator Class {#tuibinterbasetablegenerator-class-1 .unnumbered}

[\[dorm.adapter.UIB.Interbase.TUIBInterbaseTableGenerator\]]{#dorm.adapter.UIB.Interbase.TUIBInterbaseTableGenerator
label="dorm.adapter.UIB.Interbase.TUIBInterbaseTableGenerator"}

#### **Hierarchy** {#hierarchy-20 .unnumbered}

TUIBInterbaseTableGenerator $>$

TUIBBaseTableSequence

([\[dorm.adapter.UIB.BaseAdapter.TUIBBaseTableSequence\]](#dorm.adapter.UIB.BaseAdapter.TUIBBaseTableSequence){reference-type="ref"
reference="dorm.adapter.UIB.BaseAdapter.TUIBBaseTableSequence"}) $>$

TdormInterfacedObject

([\[dorm.Commons.TdormInterfacedObject\]](#dorm.Commons.TdormInterfacedObject){reference-type="ref"
reference="dorm.Commons.TdormInterfacedObject"}) $>$ TInterfacedObject

#### **Methods** {#methods-19 .unnumbered}

##### GetSequenceFormatTemplate {#getsequenceformattemplate-4 .unnumbered}

[\[dorm.adapter.UIB.Interbase.TUIBInterbaseTableGenerator-GetSequenceFormatTemplate\]]{#dorm.adapter.UIB.Interbase.TUIBInterbaseTableGenerator-GetSequenceFormatTemplate
label="dorm.adapter.UIB.Interbase.TUIBInterbaseTableGenerator-GetSequenceFormatTemplate"}

protected function GetSequenceFormatTemplate: String; override;

##### register {#register-10 .unnumbered}

[\[dorm.adapter.UIB.Interbase.TUIBInterbaseTableGenerator-register\]]{#dorm.adapter.UIB.Interbase.TUIBInterbaseTableGenerator-register
label="dorm.adapter.UIB.Interbase.TUIBInterbaseTableGenerator-register"}

public class procedure register;

Unit dorm.adapters {#dorm.adapters}
==================

Unit dorm.Collections {#dorm.Collections}
=====================

Description
-----------

\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*
Copyright 2010-2015 Daniele Teti

Licensed under the Apache License, Version 2.0 (the \"License\"); you
may not use this file except in compliance with the License. You may
obtain a copy of the License at

<http://www.apache.org/licenses/LICENSE-2.0>

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an \"AS IS\" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.
\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*

Overview
--------

\[\\texttt{\\begin{ttfamily}TdormComparer\\end{ttfamily} Class}\]

:   

\[\\texttt{\\begin{ttfamily}TdormReverseComparer\\end{ttfamily} Class}\]

:   

```{=html}
<!-- -->
```

`NewList`

:   

`NewList`

:   

Classes, Interfaces, Objects and Records
----------------------------------------

### **TdormComparer Class** {#tdormcomparer-class .unnumbered}

### TdormComparer Class {#tdormcomparer-class-1 .unnumbered}

[\[dorm.Collections.TdormComparer\]]{#dorm.Collections.TdormComparer
label="dorm.Collections.TdormComparer"}

#### **Hierarchy** {#hierarchy-21 .unnumbered}

TdormComparer $>$ TComparer

#### **Fields** {#fields-8 .unnumbered}

[\[dorm.Collections.TdormComparer-FAttributeName\]]{#dorm.Collections.TdormComparer-FAttributeName
label="dorm.Collections.TdormComparer-FAttributeName"}

protected FAttributeName: string;

#### **Methods** {#methods-20 .unnumbered}

##### Compare {#compare .unnumbered}

[\[dorm.Collections.TdormComparer-Compare\]]{#dorm.Collections.TdormComparer-Compare
label="dorm.Collections.TdormComparer-Compare"}

public function Compare(const Left, Right: T): Integer; override;

##### Create {#create-4 .unnumbered}

[\[dorm.Collections.TdormComparer-Create\]]{#dorm.Collections.TdormComparer-Create
label="dorm.Collections.TdormComparer-Create"}

public constructor Create(const AttributeName: string);

### **TdormReverseComparer Class** {#tdormreversecomparer-class .unnumbered}

### TdormReverseComparer Class {#tdormreversecomparer-class-1 .unnumbered}

[\[dorm.Collections.TdormReverseComparer\]]{#dorm.Collections.TdormReverseComparer
label="dorm.Collections.TdormReverseComparer"}

#### **Hierarchy** {#hierarchy-22 .unnumbered}

TdormReverseComparer $>$

TdormComparer

([\[dorm.Collections.TdormComparer\]](#dorm.Collections.TdormComparer){reference-type="ref"
reference="dorm.Collections.TdormComparer"}) $>$ TComparer

#### **Methods** {#methods-21 .unnumbered}

##### Compare {#compare-1 .unnumbered}

[\[dorm.Collections.TdormReverseComparer-Compare\]]{#dorm.Collections.TdormReverseComparer-Compare
label="dorm.Collections.TdormReverseComparer-Compare"}

public function Compare(const Left, Right: T): Integer; override;

Functions and Procedures
------------------------

### **NewList** {#newlist .unnumbered}

### NewList {#newlist-1 .unnumbered}

[\[dorm.Collections-NewList\]]{#dorm.Collections-NewList
label="dorm.Collections-NewList"}

function NewList(AOwnObjects: Boolean = true): TObjectList$<$TObject$>$;
overload;

### **NewList** {#newlist-2 .unnumbered}

### NewList {#newlist-3 .unnumbered}

[\[dorm.Collections-NewList\]]{#dorm.Collections-NewList
label="dorm.Collections-NewList"}

function NewList(Objects: array of TObject; AOwnObjects: Boolean = true)
: TObjectList$<$TObject$>$; overload;

Unit dorm.Commons {#dorm.Commons}
=================

Description
-----------

\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*
Copyright 2010-2015 Daniele Teti

Licensed under the Apache License, Version 2.0 (the \"License\"); you
may not use this file except in compliance with the License. You may
obtain a copy of the License at

<http://www.apache.org/licenses/LICENSE-2.0>

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an \"AS IS\" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.
\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*

Overview
--------

\[\\texttt{\\begin{ttfamily}EdormException\\end{ttfamily} Class}\]

:   

\[\\texttt{\\begin{ttfamily}EdormValidationException\\end{ttfamily} Class}\]

:   

\[\\texttt{\\begin{ttfamily}EdormLockingException\\end{ttfamily} Class}\]

:   

\[\\texttt{\\begin{ttfamily}TdormInterfacedObject\\end{ttfamily} Class}\]

:   

\[\\texttt{\\begin{ttfamily}TdormBaseObject\\end{ttfamily} Class}\]

:   

\[\\texttt{\\begin{ttfamily}IdormLogger\\end{ttfamily} Interface}\]

:   

\[\\texttt{\\begin{ttfamily}IDataBaseBuilder\\end{ttfamily} Interface}\]

:   

\[\\texttt{\\begin{ttfamily}IdormCommand\\end{ttfamily} Interface}\]

:   

\[\\texttt{\\begin{ttfamily}IList\\end{ttfamily} Interface}\]

:   

\[\\texttt{\\begin{ttfamily}IdormPersistStrategy\\end{ttfamily} Interface}\]

:   

\[\\texttt{\\begin{ttfamily}TdormListEnumerator\\end{ttfamily} Class}\]

:   

\[\\texttt{\\begin{ttfamily}IdormKeysGenerator\\end{ttfamily} Interface}\]

:   

\[\\texttt{\\begin{ttfamily}IWrappedList\\end{ttfamily} Interface}\]

:   

\[\\texttt{\\begin{ttfamily}TDuckTypedList\\end{ttfamily} Class}\]

:   

\[\\texttt{\\begin{ttfamily}TdormValidateable\\end{ttfamily} Class}\]

:   

\[\\texttt{\\begin{ttfamily}TDuckTypedObject\\end{ttfamily} Class}\]

:   

```{=html}
<!-- -->
```

`GetPKMappingIndex`

:   

`GetPKMappingIndexes`

:   

`GetMappingRelationByPropertyName`

:   

`GetMappingBelongsToByPropertyName`

:   

`GetSelectFieldsList`

:   

`WrapAsList`

:   

`WrapAsValidateableObject`

:   

Classes, Interfaces, Objects and Records
----------------------------------------

### **EdormException Class** {#edormexception-class .unnumbered}

### EdormException Class {#edormexception-class-1 .unnumbered}

[\[dorm.Commons.EdormException\]]{#dorm.Commons.EdormException
label="dorm.Commons.EdormException"}

#### **Hierarchy** {#hierarchy-23 .unnumbered}

EdormException $>$ Exception

### **EdormValidationException Class** {#edormvalidationexception-class .unnumbered}

### EdormValidationException Class {#edormvalidationexception-class-1 .unnumbered}

[\[dorm.Commons.EdormValidationException\]]{#dorm.Commons.EdormValidationException
label="dorm.Commons.EdormValidationException"}

#### **Hierarchy** {#hierarchy-24 .unnumbered}

EdormValidationException $>$

EdormException

([\[dorm.Commons.EdormException\]](#dorm.Commons.EdormException){reference-type="ref"
reference="dorm.Commons.EdormException"}) $>$ Exception

### **EdormLockingException Class** {#edormlockingexception-class .unnumbered}

### EdormLockingException Class {#edormlockingexception-class-1 .unnumbered}

[\[dorm.Commons.EdormLockingException\]]{#dorm.Commons.EdormLockingException
label="dorm.Commons.EdormLockingException"}

#### **Hierarchy** {#hierarchy-25 .unnumbered}

EdormLockingException $>$

EdormException

([\[dorm.Commons.EdormException\]](#dorm.Commons.EdormException){reference-type="ref"
reference="dorm.Commons.EdormException"}) $>$ Exception

### **TdormInterfacedObject Class** {#tdorminterfacedobject-class .unnumbered}

### TdormInterfacedObject Class {#tdorminterfacedobject-class-1 .unnumbered}

[\[dorm.Commons.TdormInterfacedObject\]]{#dorm.Commons.TdormInterfacedObject
label="dorm.Commons.TdormInterfacedObject"}

#### **Hierarchy** {#hierarchy-26 .unnumbered}

TdormInterfacedObject $>$ TInterfacedObject

#### **Methods** {#methods-22 .unnumbered}

##### Create {#create-5 .unnumbered}

[\[dorm.Commons.TdormInterfacedObject-Create\]]{#dorm.Commons.TdormInterfacedObject-Create
label="dorm.Commons.TdormInterfacedObject-Create"}

public constructor Create; virtual;

### **TdormBaseObject Class** {#tdormbaseobject-class .unnumbered}

### TdormBaseObject Class {#tdormbaseobject-class-1 .unnumbered}

[\[dorm.Commons.TdormBaseObject\]]{#dorm.Commons.TdormBaseObject
label="dorm.Commons.TdormBaseObject"}

#### **Hierarchy** {#hierarchy-27 .unnumbered}

TdormBaseObject $>$ TObject

#### **Properties** {#properties-2 .unnumbered}

[\[dorm.Commons.TdormBaseObject-ObjStatus\]]{#dorm.Commons.TdormBaseObject-ObjStatus
label="dorm.Commons.TdormBaseObject-ObjStatus"}

public property ObjStatus: TdormObjectStatus read FObjStatus write
SetObjStatus;

#### **Methods** {#methods-23 .unnumbered}

##### ObjStatusAsString {#objstatusasstring .unnumbered}

[\[dorm.Commons.TdormBaseObject-ObjStatusAsString\]]{#dorm.Commons.TdormBaseObject-ObjStatusAsString
label="dorm.Commons.TdormBaseObject-ObjStatusAsString"}

public function ObjStatusAsString: string;

### **IdormLogger Interface** {#idormlogger-interface .unnumbered}

### IdormLogger Interface {#idormlogger-interface-1 .unnumbered}

[\[dorm.Commons.IdormLogger\]]{#dorm.Commons.IdormLogger
label="dorm.Commons.IdormLogger"}

#### **Hierarchy** {#hierarchy-28 .unnumbered}

IdormLogger $>$ IInterface

#### **Methods** {#methods-24 .unnumbered}

##### EnterLevel {#enterlevel .unnumbered}

[\[dorm.Commons.IdormLogger-EnterLevel\]]{#dorm.Commons.IdormLogger-EnterLevel
label="dorm.Commons.IdormLogger-EnterLevel"}

public procedure EnterLevel(const Value: string);

##### ExitLevel {#exitlevel .unnumbered}

[\[dorm.Commons.IdormLogger-ExitLevel\]]{#dorm.Commons.IdormLogger-ExitLevel
label="dorm.Commons.IdormLogger-ExitLevel"}

public procedure ExitLevel(const Value: string);

##### Error {#error .unnumbered}

[\[dorm.Commons.IdormLogger-Error\]]{#dorm.Commons.IdormLogger-Error
label="dorm.Commons.IdormLogger-Error"}

public procedure Error(const Value: string);

##### Warning {#warning .unnumbered}

[\[dorm.Commons.IdormLogger-Warning\]]{#dorm.Commons.IdormLogger-Warning
label="dorm.Commons.IdormLogger-Warning"}

public procedure Warning(const Value: string);

##### Info {#info .unnumbered}

[\[dorm.Commons.IdormLogger-Info\]]{#dorm.Commons.IdormLogger-Info
label="dorm.Commons.IdormLogger-Info"}

public procedure Info(const Value: string);

##### Debug {#debug .unnumbered}

[\[dorm.Commons.IdormLogger-Debug\]]{#dorm.Commons.IdormLogger-Debug
label="dorm.Commons.IdormLogger-Debug"}

public procedure Debug(const Value: string);

### **IDataBaseBuilder Interface** {#idatabasebuilder-interface .unnumbered}

### IDataBaseBuilder Interface {#idatabasebuilder-interface-1 .unnumbered}

[\[dorm.Commons.IDataBaseBuilder\]]{#dorm.Commons.IDataBaseBuilder
label="dorm.Commons.IDataBaseBuilder"}

#### **Hierarchy** {#hierarchy-29 .unnumbered}

IDataBaseBuilder $>$ IInterface

#### **Methods** {#methods-25 .unnumbered}

##### Execute {#execute-7 .unnumbered}

[\[dorm.Commons.IDataBaseBuilder-Execute\]]{#dorm.Commons.IDataBaseBuilder-Execute
label="dorm.Commons.IDataBaseBuilder-Execute"}

public procedure Execute;

### **IdormCommand Interface** {#idormcommand-interface .unnumbered}

### IdormCommand Interface {#idormcommand-interface-1 .unnumbered}

[\[dorm.Commons.IdormCommand\]]{#dorm.Commons.IdormCommand
label="dorm.Commons.IdormCommand"}

#### **Hierarchy** {#hierarchy-30 .unnumbered}

IdormCommand $>$ IInterface

#### **Methods** {#methods-26 .unnumbered}

##### GetSQL {#getsql .unnumbered}

[\[dorm.Commons.IdormCommand-GetSQL\]]{#dorm.Commons.IdormCommand-GetSQL
label="dorm.Commons.IdormCommand-GetSQL"}

public function GetSQL: string;

### **IList Interface** {#ilist-interface .unnumbered}

### IList Interface {#ilist-interface-1 .unnumbered}

[\[dorm.Commons.IList\]]{#dorm.Commons.IList label="dorm.Commons.IList"}

#### **Hierarchy** {#hierarchy-31 .unnumbered}

IList $>$ IInterface

#### **Methods** {#methods-27 .unnumbered}

##### Add {#add .unnumbered}

[\[dorm.Commons.IList-Add\]]{#dorm.Commons.IList-Add
label="dorm.Commons.IList-Add"}

public function Add(const Value: TObject): Integer;

##### Clear {#clear .unnumbered}

[\[dorm.Commons.IList-Clear\]]{#dorm.Commons.IList-Clear
label="dorm.Commons.IList-Clear"}

public procedure Clear;

##### Count {#count-5 .unnumbered}

[\[dorm.Commons.IList-Count\]]{#dorm.Commons.IList-Count
label="dorm.Commons.IList-Count"}

public function Count: Integer;

##### GetItem {#getitem .unnumbered}

[\[dorm.Commons.IList-GetItem\]]{#dorm.Commons.IList-GetItem
label="dorm.Commons.IList-GetItem"}

public function GetItem(index: Integer): TObject;

### **IdormPersistStrategy Interface** {#idormpersiststrategy-interface .unnumbered}

### IdormPersistStrategy Interface {#idormpersiststrategy-interface-1 .unnumbered}

[\[dorm.Commons.IdormPersistStrategy\]]{#dorm.Commons.IdormPersistStrategy
label="dorm.Commons.IdormPersistStrategy"}

#### **Hierarchy** {#hierarchy-32 .unnumbered}

IdormPersistStrategy $>$ IInterface

#### **Methods** {#methods-28 .unnumbered}

##### Insert {#insert-5 .unnumbered}

[\[dorm.Commons.IdormPersistStrategy-Insert\]]{#dorm.Commons.IdormPersistStrategy-Insert
label="dorm.Commons.IdormPersistStrategy-Insert"}

public function Insert(ARttiType: TRttiType; AObject: TObject;
AMappingTable: TMappingTable): TValue;

##### Update {#update-5 .unnumbered}

[\[dorm.Commons.IdormPersistStrategy-Update\]]{#dorm.Commons.IdormPersistStrategy-Update
label="dorm.Commons.IdormPersistStrategy-Update"}

public function Update(ARttiType: TRttiType; AObject: TObject;
AMappingTable: TMappingTable; ACurrentVersion: Int64): Int64;

##### Delete {#delete-5 .unnumbered}

[\[dorm.Commons.IdormPersistStrategy-Delete\]]{#dorm.Commons.IdormPersistStrategy-Delete
label="dorm.Commons.IdormPersistStrategy-Delete"}

public function Delete(ARttiType: TRttiType; AObject: TObject;
AMappingTable: TMappingTable; ACurrentVersion: Int64): Int64;

##### Load {#load-15 .unnumbered}

[\[dorm.Commons.IdormPersistStrategy-Load\]]{#dorm.Commons.IdormPersistStrategy-Load
label="dorm.Commons.IdormPersistStrategy-Load"}

public function Load(ARttiType: TRttiType; AMappingTable: TMappingTable;
const Value: TValue; AObject: TObject): boolean; overload;

##### Load {#load-16 .unnumbered}

[\[dorm.Commons.IdormPersistStrategy-Load\]]{#dorm.Commons.IdormPersistStrategy-Load
label="dorm.Commons.IdormPersistStrategy-Load"}

public function Load(ARttiType: TRttiType; AMappingTable: TMappingTable;
AMappingRelationField: TMappingField; const Value: TValue; AObject:
TObject) : boolean; overload;

##### DeleteAll {#deleteall-5 .unnumbered}

[\[dorm.Commons.IdormPersistStrategy-DeleteAll\]]{#dorm.Commons.IdormPersistStrategy-DeleteAll
label="dorm.Commons.IdormPersistStrategy-DeleteAll"}

public procedure DeleteAll(AMappingTable: TMappingTable);

##### Count {#count-6 .unnumbered}

[\[dorm.Commons.IdormPersistStrategy-Count\]]{#dorm.Commons.IdormPersistStrategy-Count
label="dorm.Commons.IdormPersistStrategy-Count"}

public function Count(AMappingTable: TMappingTable): Int64;

##### LoadList {#loadlist-7 .unnumbered}

[\[dorm.Commons.IdormPersistStrategy-LoadList\]]{#dorm.Commons.IdormPersistStrategy-LoadList
label="dorm.Commons.IdormPersistStrategy-LoadList"}

public procedure LoadList(AList: TObject; ARttiType: TRttiType;
AMappingTable: TMappingTable; ACriteria: ICriteria); overload;

function List(ARttiType: TRttiType; ATableName: string; AMappingFields:
TMappingFieldList; AdormSearchCriteria: ICustomCriteria):
TObjectList$<$TObject$>$; overload; procedure FillList(AList: TObject;
ARttiType: TRttiType; ATableName: string; AMappingFields:
TMappingFieldList; AdormSearchCriteria: ICustomCriteria); overload;

##### GetLastInsertOID {#getlastinsertoid-4 .unnumbered}

[\[dorm.Commons.IdormPersistStrategy-GetLastInsertOID\]]{#dorm.Commons.IdormPersistStrategy-GetLastInsertOID
label="dorm.Commons.IdormPersistStrategy-GetLastInsertOID"}

public function GetLastInsertOID: TValue;

##### ConfigureStrategy {#configurestrategy-4 .unnumbered}

[\[dorm.Commons.IdormPersistStrategy-ConfigureStrategy\]]{#dorm.Commons.IdormPersistStrategy-ConfigureStrategy
label="dorm.Commons.IdormPersistStrategy-ConfigureStrategy"}

public procedure ConfigureStrategy(ConfigurationInfo: ISuperObject);

##### InitStrategy {#initstrategy-4 .unnumbered}

[\[dorm.Commons.IdormPersistStrategy-InitStrategy\]]{#dorm.Commons.IdormPersistStrategy-InitStrategy
label="dorm.Commons.IdormPersistStrategy-InitStrategy"}

public procedure InitStrategy;

##### StartTransaction {#starttransaction-7 .unnumbered}

[\[dorm.Commons.IdormPersistStrategy-StartTransaction\]]{#dorm.Commons.IdormPersistStrategy-StartTransaction
label="dorm.Commons.IdormPersistStrategy-StartTransaction"}

public procedure StartTransaction;

##### Commit {#commit-5 .unnumbered}

[\[dorm.Commons.IdormPersistStrategy-Commit\]]{#dorm.Commons.IdormPersistStrategy-Commit
label="dorm.Commons.IdormPersistStrategy-Commit"}

public procedure Commit;

##### Rollback {#rollback-5 .unnumbered}

[\[dorm.Commons.IdormPersistStrategy-Rollback\]]{#dorm.Commons.IdormPersistStrategy-Rollback
label="dorm.Commons.IdormPersistStrategy-Rollback"}

public procedure Rollback;

##### InTransaction {#intransaction-4 .unnumbered}

[\[dorm.Commons.IdormPersistStrategy-InTransaction\]]{#dorm.Commons.IdormPersistStrategy-InTransaction
label="dorm.Commons.IdormPersistStrategy-InTransaction"}

public function InTransaction: boolean;

##### SetLogger {#setlogger-4 .unnumbered}

[\[dorm.Commons.IdormPersistStrategy-SetLogger\]]{#dorm.Commons.IdormPersistStrategy-SetLogger
label="dorm.Commons.IdormPersistStrategy-SetLogger"}

public procedure SetLogger(ALogger: IdormLogger);

##### RawExecute {#rawexecute-4 .unnumbered}

[\[dorm.Commons.IdormPersistStrategy-RawExecute\]]{#dorm.Commons.IdormPersistStrategy-RawExecute
label="dorm.Commons.IdormPersistStrategy-RawExecute"}

public function RawExecute(SQL: string): Int64;

##### ExecuteAndGetFirst {#executeandgetfirst-4 .unnumbered}

[\[dorm.Commons.IdormPersistStrategy-ExecuteAndGetFirst\]]{#dorm.Commons.IdormPersistStrategy-ExecuteAndGetFirst
label="dorm.Commons.IdormPersistStrategy-ExecuteAndGetFirst"}

public function ExecuteAndGetFirst(SQL: string): Int64;

##### EscapeString {#escapestring-3 .unnumbered}

[\[dorm.Commons.IdormPersistStrategy-EscapeString\]]{#dorm.Commons.IdormPersistStrategy-EscapeString
label="dorm.Commons.IdormPersistStrategy-EscapeString"}

public function EscapeString(const Value: string): string;

##### EscapeDate {#escapedate-3 .unnumbered}

[\[dorm.Commons.IdormPersistStrategy-EscapeDate\]]{#dorm.Commons.IdormPersistStrategy-EscapeDate
label="dorm.Commons.IdormPersistStrategy-EscapeDate"}

public function EscapeDate(const Value: TDate): string;

##### EscapeDateTime {#escapedatetime-4 .unnumbered}

[\[dorm.Commons.IdormPersistStrategy-EscapeDateTime\]]{#dorm.Commons.IdormPersistStrategy-EscapeDateTime
label="dorm.Commons.IdormPersistStrategy-EscapeDateTime"}

public function EscapeDateTime(const Value: TDate): string;

##### GetSelectSQL {#getselectsql-2 .unnumbered}

[\[dorm.Commons.IdormPersistStrategy-GetSelectSQL\]]{#dorm.Commons.IdormPersistStrategy-GetSelectSQL
label="dorm.Commons.IdormPersistStrategy-GetSelectSQL"}

public function GetSelectSQL(ACriteria: ICriteria; AMappingTable:
TMappingTable): string;

##### GetCountSQL {#getcountsql-1 .unnumbered}

[\[dorm.Commons.IdormPersistStrategy-GetCountSQL\]]{#dorm.Commons.IdormPersistStrategy-GetCountSQL
label="dorm.Commons.IdormPersistStrategy-GetCountSQL"}

public function GetCountSQL(ACriteria: ICriteria; AMappingTable:
TMappingTable): string;

##### GetDatabaseBuilder {#getdatabasebuilder-3 .unnumbered}

[\[dorm.Commons.IdormPersistStrategy-GetDatabaseBuilder\]]{#dorm.Commons.IdormPersistStrategy-GetDatabaseBuilder
label="dorm.Commons.IdormPersistStrategy-GetDatabaseBuilder"}

public function GetDatabaseBuilder(AEntities: TList$<$string$>$;
AMappings: ICacheMappingStrategy) : IDataBaseBuilder;

##### ExecuteCommand {#executecommand-4 .unnumbered}

[\[dorm.Commons.IdormPersistStrategy-ExecuteCommand\]]{#dorm.Commons.IdormPersistStrategy-ExecuteCommand
label="dorm.Commons.IdormPersistStrategy-ExecuteCommand"}

public function ExecuteCommand(ACommand: IdormCommand): Int64;

### **TdormListEnumerator Class** {#tdormlistenumerator-class .unnumbered}

### TdormListEnumerator Class {#tdormlistenumerator-class-1 .unnumbered}

[\[dorm.Commons.TdormListEnumerator\]]{#dorm.Commons.TdormListEnumerator
label="dorm.Commons.TdormListEnumerator"}

#### **Hierarchy** {#hierarchy-33 .unnumbered}

TdormListEnumerator $>$ TEnumerator

#### **Fields** {#fields-9 .unnumbered}

[\[dorm.Commons.TdormListEnumerator-FPosition\]]{#dorm.Commons.TdormListEnumerator-FPosition
label="dorm.Commons.TdormListEnumerator-FPosition"}

protected FPosition: Int64;

[\[dorm.Commons.TdormListEnumerator-FDuckTypedList\]]{#dorm.Commons.TdormListEnumerator-FDuckTypedList
label="dorm.Commons.TdormListEnumerator-FDuckTypedList"}

protected FDuckTypedList: TDuckTypedList;

#### **Methods** {#methods-29 .unnumbered}

##### DoGetCurrent {#dogetcurrent .unnumbered}

[\[dorm.Commons.TdormListEnumerator-DoGetCurrent\]]{#dorm.Commons.TdormListEnumerator-DoGetCurrent
label="dorm.Commons.TdormListEnumerator-DoGetCurrent"}

protected function DoGetCurrent: TObject; override;

##### DoMoveNext {#domovenext .unnumbered}

[\[dorm.Commons.TdormListEnumerator-DoMoveNext\]]{#dorm.Commons.TdormListEnumerator-DoMoveNext
label="dorm.Commons.TdormListEnumerator-DoMoveNext"}

protected function DoMoveNext: boolean; override;

##### Create {#create-6 .unnumbered}

[\[dorm.Commons.TdormListEnumerator-Create\]]{#dorm.Commons.TdormListEnumerator-Create
label="dorm.Commons.TdormListEnumerator-Create"}

public constructor Create(ADuckTypedList: TDuckTypedList);

### **IdormKeysGenerator Interface** {#idormkeysgenerator-interface .unnumbered}

### IdormKeysGenerator Interface {#idormkeysgenerator-interface-1 .unnumbered}

[\[dorm.Commons.IdormKeysGenerator\]]{#dorm.Commons.IdormKeysGenerator
label="dorm.Commons.IdormKeysGenerator"}

#### **Hierarchy** {#hierarchy-34 .unnumbered}

IdormKeysGenerator $>$ IInterface

#### **Methods** {#methods-30 .unnumbered}

##### NewStringKey {#newstringkey-2 .unnumbered}

[\[dorm.Commons.IdormKeysGenerator-NewStringKey\]]{#dorm.Commons.IdormKeysGenerator-NewStringKey
label="dorm.Commons.IdormKeysGenerator-NewStringKey"}

public function NewStringKey(const Entity: string): string;

##### NewIntegerKey {#newintegerkey-2 .unnumbered}

[\[dorm.Commons.IdormKeysGenerator-NewIntegerKey\]]{#dorm.Commons.IdormKeysGenerator-NewIntegerKey
label="dorm.Commons.IdormKeysGenerator-NewIntegerKey"}

public function NewIntegerKey(const Entity: string): UInt64;

##### SetPersistStrategy {#setpersiststrategy-2 .unnumbered}

[\[dorm.Commons.IdormKeysGenerator-SetPersistStrategy\]]{#dorm.Commons.IdormKeysGenerator-SetPersistStrategy
label="dorm.Commons.IdormKeysGenerator-SetPersistStrategy"}

public procedure SetPersistStrategy(const PersistentStrategy:
IdormPersistStrategy);

### **IWrappedList Interface** {#iwrappedlist-interface .unnumbered}

### IWrappedList Interface {#iwrappedlist-interface-1 .unnumbered}

[\[dorm.Commons.IWrappedList\]]{#dorm.Commons.IWrappedList
label="dorm.Commons.IWrappedList"}

#### **Hierarchy** {#hierarchy-35 .unnumbered}

IWrappedList $>$ IInterface

#### **Methods** {#methods-31 .unnumbered}

##### Count {#count-7 .unnumbered}

[\[dorm.Commons.IWrappedList-Count\]]{#dorm.Commons.IWrappedList-Count
label="dorm.Commons.IWrappedList-Count"}

public function Count: Integer;

##### GetItem {#getitem-1 .unnumbered}

[\[dorm.Commons.IWrappedList-GetItem\]]{#dorm.Commons.IWrappedList-GetItem
label="dorm.Commons.IWrappedList-GetItem"}

public function GetItem(const index: Integer): TObject;

##### Add {#add-1 .unnumbered}

[\[dorm.Commons.IWrappedList-Add\]]{#dorm.Commons.IWrappedList-Add
label="dorm.Commons.IWrappedList-Add"}

public procedure Add(const AObject: TObject);

##### Clear {#clear-1 .unnumbered}

[\[dorm.Commons.IWrappedList-Clear\]]{#dorm.Commons.IWrappedList-Clear
label="dorm.Commons.IWrappedList-Clear"}

public procedure Clear;

##### GetEnumerator {#getenumerator .unnumbered}

[\[dorm.Commons.IWrappedList-GetEnumerator\]]{#dorm.Commons.IWrappedList-GetEnumerator
label="dorm.Commons.IWrappedList-GetEnumerator"}

public function GetEnumerator: TdormListEnumerator;

### **TDuckTypedList Class** {#tducktypedlist-class .unnumbered}

### TDuckTypedList Class {#tducktypedlist-class-1 .unnumbered}

[\[dorm.Commons.TDuckTypedList\]]{#dorm.Commons.TDuckTypedList
label="dorm.Commons.TDuckTypedList"}

#### **Hierarchy** {#hierarchy-36 .unnumbered}

TDuckTypedList $>$ TInterfacedObject

#### **Fields** {#fields-10 .unnumbered}

[\[dorm.Commons.TDuckTypedList-FObjectAsDuck\]]{#dorm.Commons.TDuckTypedList-FObjectAsDuck
label="dorm.Commons.TDuckTypedList-FObjectAsDuck"}

protected FObjectAsDuck: TObject;

[\[dorm.Commons.TDuckTypedList-FAddMethod\]]{#dorm.Commons.TDuckTypedList-FAddMethod
label="dorm.Commons.TDuckTypedList-FAddMethod"}

protected FAddMethod: TRttiMethod;

[\[dorm.Commons.TDuckTypedList-FClearMethod\]]{#dorm.Commons.TDuckTypedList-FClearMethod
label="dorm.Commons.TDuckTypedList-FClearMethod"}

protected FClearMethod: TRttiMethod;

[\[dorm.Commons.TDuckTypedList-FCountProperty\]]{#dorm.Commons.TDuckTypedList-FCountProperty
label="dorm.Commons.TDuckTypedList-FCountProperty"}

protected FCountProperty: TRttiProperty;

[\[dorm.Commons.TDuckTypedList-FGetItemMethod\]]{#dorm.Commons.TDuckTypedList-FGetItemMethod
label="dorm.Commons.TDuckTypedList-FGetItemMethod"}

protected FGetItemMethod: TRttiMethod;

[\[dorm.Commons.TDuckTypedList-FOwnsObject\]]{#dorm.Commons.TDuckTypedList-FOwnsObject
label="dorm.Commons.TDuckTypedList-FOwnsObject"}

protected FOwnsObject: boolean;

#### **Methods** {#methods-32 .unnumbered}

##### Count {#count-8 .unnumbered}

[\[dorm.Commons.TDuckTypedList-Count\]]{#dorm.Commons.TDuckTypedList-Count
label="dorm.Commons.TDuckTypedList-Count"}

protected function Count: Integer;

##### GetItem {#getitem-2 .unnumbered}

[\[dorm.Commons.TDuckTypedList-GetItem\]]{#dorm.Commons.TDuckTypedList-GetItem
label="dorm.Commons.TDuckTypedList-GetItem"}

protected function GetItem(const index: Integer): TObject;

##### Add {#add-2 .unnumbered}

[\[dorm.Commons.TDuckTypedList-Add\]]{#dorm.Commons.TDuckTypedList-Add
label="dorm.Commons.TDuckTypedList-Add"}

protected procedure Add(const AObject: TObject);

##### Clear {#clear-2 .unnumbered}

[\[dorm.Commons.TDuckTypedList-Clear\]]{#dorm.Commons.TDuckTypedList-Clear
label="dorm.Commons.TDuckTypedList-Clear"}

protected procedure Clear;

##### Create {#create-7 .unnumbered}

[\[dorm.Commons.TDuckTypedList-Create\]]{#dorm.Commons.TDuckTypedList-Create
label="dorm.Commons.TDuckTypedList-Create"}

public constructor Create(AObjectAsDuck: TObject; AOwnsObject: boolean);

##### Destroy {#destroy-9 .unnumbered}

[\[dorm.Commons.TDuckTypedList-Destroy\]]{#dorm.Commons.TDuckTypedList-Destroy
label="dorm.Commons.TDuckTypedList-Destroy"}

public destructor Destroy; override;

##### GetEnumerator {#getenumerator-1 .unnumbered}

[\[dorm.Commons.TDuckTypedList-GetEnumerator\]]{#dorm.Commons.TDuckTypedList-GetEnumerator
label="dorm.Commons.TDuckTypedList-GetEnumerator"}

public function GetEnumerator: TdormListEnumerator;

### **TdormValidateable Class abstract** {#tdormvalidateable-class-abstract .unnumbered}

### TdormValidateable Class abstract {#tdormvalidateable-class-abstract-1 .unnumbered}

[\[dorm.Commons.TdormValidateable\]]{#dorm.Commons.TdormValidateable
label="dorm.Commons.TdormValidateable"}

#### **Hierarchy** {#hierarchy-37 .unnumbered}

TdormValidateable $>$ TObject

#### **Methods** {#methods-33 .unnumbered}

##### Validate {#validate .unnumbered}

[\[dorm.Commons.TdormValidateable-Validate\]]{#dorm.Commons.TdormValidateable-Validate
label="dorm.Commons.TdormValidateable-Validate"}

public procedure Validate; virtual; abstract;

Called at every validation. NEED TO BE INHERITED IN CHILD CLASSES

##### InsertValidate {#insertvalidate .unnumbered}

[\[dorm.Commons.TdormValidateable-InsertValidate\]]{#dorm.Commons.TdormValidateable-InsertValidate
label="dorm.Commons.TdormValidateable-InsertValidate"}

public procedure InsertValidate; virtual; abstract;

Called after \"Validate\" only while inserting

##### UpdateValidate {#updatevalidate .unnumbered}

[\[dorm.Commons.TdormValidateable-UpdateValidate\]]{#dorm.Commons.TdormValidateable-UpdateValidate
label="dorm.Commons.TdormValidateable-UpdateValidate"}

public procedure UpdateValidate; virtual; abstract;

Called after \"Validate\" only while Updating

##### DeleteValidate {#deletevalidate .unnumbered}

[\[dorm.Commons.TdormValidateable-DeleteValidate\]]{#dorm.Commons.TdormValidateable-DeleteValidate
label="dorm.Commons.TdormValidateable-DeleteValidate"}

public procedure DeleteValidate; virtual; abstract;

Called after \"Validate\" only while Deleting

##### OnBeforeLoad {#onbeforeload .unnumbered}

[\[dorm.Commons.TdormValidateable-OnBeforeLoad\]]{#dorm.Commons.TdormValidateable-OnBeforeLoad
label="dorm.Commons.TdormValidateable-OnBeforeLoad"}

public procedure OnBeforeLoad; virtual; abstract;

Events related method

##### OnAfterLoad {#onafterload .unnumbered}

[\[dorm.Commons.TdormValidateable-OnAfterLoad\]]{#dorm.Commons.TdormValidateable-OnAfterLoad
label="dorm.Commons.TdormValidateable-OnAfterLoad"}

public procedure OnAfterLoad; virtual; abstract;

##### OnBeforePersist {#onbeforepersist .unnumbered}

[\[dorm.Commons.TdormValidateable-OnBeforePersist\]]{#dorm.Commons.TdormValidateable-OnBeforePersist
label="dorm.Commons.TdormValidateable-OnBeforePersist"}

public procedure OnBeforePersist; virtual; abstract;

##### OnAfterPersist {#onafterpersist .unnumbered}

[\[dorm.Commons.TdormValidateable-OnAfterPersist\]]{#dorm.Commons.TdormValidateable-OnAfterPersist
label="dorm.Commons.TdormValidateable-OnAfterPersist"}

public procedure OnAfterPersist; virtual; abstract;

##### OnBeforeInsert {#onbeforeinsert .unnumbered}

[\[dorm.Commons.TdormValidateable-OnBeforeInsert\]]{#dorm.Commons.TdormValidateable-OnBeforeInsert
label="dorm.Commons.TdormValidateable-OnBeforeInsert"}

public procedure OnBeforeInsert; virtual; abstract;

##### OnAfterInsert {#onafterinsert .unnumbered}

[\[dorm.Commons.TdormValidateable-OnAfterInsert\]]{#dorm.Commons.TdormValidateable-OnAfterInsert
label="dorm.Commons.TdormValidateable-OnAfterInsert"}

public procedure OnAfterInsert; virtual; abstract;

##### OnBeforeUpdate {#onbeforeupdate .unnumbered}

[\[dorm.Commons.TdormValidateable-OnBeforeUpdate\]]{#dorm.Commons.TdormValidateable-OnBeforeUpdate
label="dorm.Commons.TdormValidateable-OnBeforeUpdate"}

public procedure OnBeforeUpdate; virtual; abstract;

##### OnAfterUpdate {#onafterupdate .unnumbered}

[\[dorm.Commons.TdormValidateable-OnAfterUpdate\]]{#dorm.Commons.TdormValidateable-OnAfterUpdate
label="dorm.Commons.TdormValidateable-OnAfterUpdate"}

public procedure OnAfterUpdate; virtual; abstract;

##### OnBeforeDelete {#onbeforedelete .unnumbered}

[\[dorm.Commons.TdormValidateable-OnBeforeDelete\]]{#dorm.Commons.TdormValidateable-OnBeforeDelete
label="dorm.Commons.TdormValidateable-OnBeforeDelete"}

public procedure OnBeforeDelete; virtual; abstract;

##### OnAfterDelete {#onafterdelete .unnumbered}

[\[dorm.Commons.TdormValidateable-OnAfterDelete\]]{#dorm.Commons.TdormValidateable-OnAfterDelete
label="dorm.Commons.TdormValidateable-OnAfterDelete"}

public procedure OnAfterDelete; virtual; abstract;

### **TDuckTypedObject Class** {#tducktypedobject-class .unnumbered}

### TDuckTypedObject Class {#tducktypedobject-class-1 .unnumbered}

[\[dorm.Commons.TDuckTypedObject\]]{#dorm.Commons.TDuckTypedObject
label="dorm.Commons.TDuckTypedObject"}

#### **Hierarchy** {#hierarchy-38 .unnumbered}

TDuckTypedObject $>$

TdormValidateable

([\[dorm.Commons.TdormValidateable\]](#dorm.Commons.TdormValidateable){reference-type="ref"
reference="dorm.Commons.TdormValidateable"}) $>$ TObject

#### **Methods** {#methods-34 .unnumbered}

##### Validate {#validate-1 .unnumbered}

[\[dorm.Commons.TDuckTypedObject-Validate\]]{#dorm.Commons.TDuckTypedObject-Validate
label="dorm.Commons.TDuckTypedObject-Validate"}

public procedure Validate; override;

Called at every validation. NEED TO BE IMPLEMENTED IF VALIDATION IS
NEEDED

##### InsertValidate {#insertvalidate-1 .unnumbered}

[\[dorm.Commons.TDuckTypedObject-InsertValidate\]]{#dorm.Commons.TDuckTypedObject-InsertValidate
label="dorm.Commons.TDuckTypedObject-InsertValidate"}

public procedure InsertValidate; override;

Called after \"Validate\" only while inserting

##### UpdateValidate {#updatevalidate-1 .unnumbered}

[\[dorm.Commons.TDuckTypedObject-UpdateValidate\]]{#dorm.Commons.TDuckTypedObject-UpdateValidate
label="dorm.Commons.TDuckTypedObject-UpdateValidate"}

public procedure UpdateValidate; override;

Called after \"Validate\" only while Updating

##### DeleteValidate {#deletevalidate-1 .unnumbered}

[\[dorm.Commons.TDuckTypedObject-DeleteValidate\]]{#dorm.Commons.TDuckTypedObject-DeleteValidate
label="dorm.Commons.TDuckTypedObject-DeleteValidate"}

public procedure DeleteValidate; override;

Called after \"Validate\" only while Deleting

##### OnAfterLoad {#onafterload-1 .unnumbered}

[\[dorm.Commons.TDuckTypedObject-OnAfterLoad\]]{#dorm.Commons.TDuckTypedObject-OnAfterLoad
label="dorm.Commons.TDuckTypedObject-OnAfterLoad"}

public procedure OnAfterLoad; override;

##### OnBeforeLoad {#onbeforeload-1 .unnumbered}

[\[dorm.Commons.TDuckTypedObject-OnBeforeLoad\]]{#dorm.Commons.TDuckTypedObject-OnBeforeLoad
label="dorm.Commons.TDuckTypedObject-OnBeforeLoad"}

public procedure OnBeforeLoad; override;

##### OnBeforePersist {#onbeforepersist-1 .unnumbered}

[\[dorm.Commons.TDuckTypedObject-OnBeforePersist\]]{#dorm.Commons.TDuckTypedObject-OnBeforePersist
label="dorm.Commons.TDuckTypedObject-OnBeforePersist"}

public procedure OnBeforePersist; override;

##### OnAfterPersist {#onafterpersist-1 .unnumbered}

[\[dorm.Commons.TDuckTypedObject-OnAfterPersist\]]{#dorm.Commons.TDuckTypedObject-OnAfterPersist
label="dorm.Commons.TDuckTypedObject-OnAfterPersist"}

public procedure OnAfterPersist; override;

##### OnBeforeInsert {#onbeforeinsert-1 .unnumbered}

[\[dorm.Commons.TDuckTypedObject-OnBeforeInsert\]]{#dorm.Commons.TDuckTypedObject-OnBeforeInsert
label="dorm.Commons.TDuckTypedObject-OnBeforeInsert"}

public procedure OnBeforeInsert; override;

##### OnAfterInsert {#onafterinsert-1 .unnumbered}

[\[dorm.Commons.TDuckTypedObject-OnAfterInsert\]]{#dorm.Commons.TDuckTypedObject-OnAfterInsert
label="dorm.Commons.TDuckTypedObject-OnAfterInsert"}

public procedure OnAfterInsert; override;

##### OnBeforeUpdate {#onbeforeupdate-1 .unnumbered}

[\[dorm.Commons.TDuckTypedObject-OnBeforeUpdate\]]{#dorm.Commons.TDuckTypedObject-OnBeforeUpdate
label="dorm.Commons.TDuckTypedObject-OnBeforeUpdate"}

public procedure OnBeforeUpdate; override;

##### OnAfterUpdate {#onafterupdate-1 .unnumbered}

[\[dorm.Commons.TDuckTypedObject-OnAfterUpdate\]]{#dorm.Commons.TDuckTypedObject-OnAfterUpdate
label="dorm.Commons.TDuckTypedObject-OnAfterUpdate"}

public procedure OnAfterUpdate; override;

##### OnBeforeDelete {#onbeforedelete-1 .unnumbered}

[\[dorm.Commons.TDuckTypedObject-OnBeforeDelete\]]{#dorm.Commons.TDuckTypedObject-OnBeforeDelete
label="dorm.Commons.TDuckTypedObject-OnBeforeDelete"}

public procedure OnBeforeDelete; override;

##### OnAfterDelete {#onafterdelete-1 .unnumbered}

[\[dorm.Commons.TDuckTypedObject-OnAfterDelete\]]{#dorm.Commons.TDuckTypedObject-OnAfterDelete
label="dorm.Commons.TDuckTypedObject-OnAfterDelete"}

public procedure OnAfterDelete; override;

##### Create {#create-8 .unnumbered}

[\[dorm.Commons.TDuckTypedObject-Create\]]{#dorm.Commons.TDuckTypedObject-Create
label="dorm.Commons.TDuckTypedObject-Create"}

public constructor Create;

##### WrapObject {#wrapobject .unnumbered}

[\[dorm.Commons.TDuckTypedObject-WrapObject\]]{#dorm.Commons.TDuckTypedObject-WrapObject
label="dorm.Commons.TDuckTypedObject-WrapObject"}

public function WrapObject(AObject: TObject): TdormValidateable;

##### Destroy {#destroy-10 .unnumbered}

[\[dorm.Commons.TDuckTypedObject-Destroy\]]{#dorm.Commons.TDuckTypedObject-Destroy
label="dorm.Commons.TDuckTypedObject-Destroy"}

public destructor Destroy; override;

Functions and Procedures
------------------------

### **GetPKMappingIndex** {#getpkmappingindex .unnumbered}

### GetPKMappingIndex {#getpkmappingindex-1 .unnumbered}

[\[dorm.Commons-GetPKMappingIndex\]]{#dorm.Commons-GetPKMappingIndex
label="dorm.Commons-GetPKMappingIndex"}

function GetPKMappingIndex(const AMappingFields: TMappingFieldList):
Integer;

### **GetPKMappingIndexes** {#getpkmappingindexes .unnumbered}

### GetPKMappingIndexes {#getpkmappingindexes-1 .unnumbered}

[\[dorm.Commons-GetPKMappingIndexes\]]{#dorm.Commons-GetPKMappingIndexes
label="dorm.Commons-GetPKMappingIndexes"}

function GetPKMappingIndexes(const AMappingFields: TMappingFieldList):
TIntegerDynArray;

### **GetMappingRelationByPropertyName** {#getmappingrelationbypropertyname .unnumbered}

### GetMappingRelationByPropertyName {#getmappingrelationbypropertyname-1 .unnumbered}

[\[dorm.Commons-GetMappingRelationByPropertyName\]]{#dorm.Commons-GetMappingRelationByPropertyName
label="dorm.Commons-GetMappingRelationByPropertyName"}

function GetMappingRelationByPropertyName(ARelationList:
TMappingRelationList; const APropertyName: string): TMappingRelation;

### **GetMappingBelongsToByPropertyName** {#getmappingbelongstobypropertyname .unnumbered}

### GetMappingBelongsToByPropertyName {#getmappingbelongstobypropertyname-1 .unnumbered}

[\[dorm.Commons-GetMappingBelongsToByPropertyName\]]{#dorm.Commons-GetMappingBelongsToByPropertyName
label="dorm.Commons-GetMappingBelongsToByPropertyName"}

function GetMappingBelongsToByPropertyName(ARelationList:
TMappingBelongsToList; const APropertyName: string): TMappingBelongsTo;

### **GetSelectFieldsList** {#getselectfieldslist .unnumbered}

### GetSelectFieldsList {#getselectfieldslist-1 .unnumbered}

[\[dorm.Commons-GetSelectFieldsList\]]{#dorm.Commons-GetSelectFieldsList
label="dorm.Commons-GetSelectFieldsList"}

function GetSelectFieldsList(AMapping: TMappingFieldList;
AWithPrimaryKey: boolean): string;

### **WrapAsList** {#wrapaslist .unnumbered}

### WrapAsList {#wrapaslist-1 .unnumbered}

[\[dorm.Commons-WrapAsList\]]{#dorm.Commons-WrapAsList
label="dorm.Commons-WrapAsList"}

function WrapAsList(const AObject: TObject; AOwnsObject: boolean =
false): IWrappedList;

### **WrapAsValidateableObject** {#wrapasvalidateableobject .unnumbered}

### WrapAsValidateableObject {#wrapasvalidateableobject-1 .unnumbered}

[\[dorm.Commons-WrapAsValidateableObject\]]{#dorm.Commons-WrapAsValidateableObject
label="dorm.Commons-WrapAsValidateableObject"}

function WrapAsValidateableObject(AObject: TObject;
AValidateableDuckObject: TDuckTypedObject = nil) : TdormValidateable;

Types
-----

### **TdormEnvironment** {#tdormenvironment .unnumbered}

### TdormEnvironment {#tdormenvironment-1 .unnumbered}

[\[dorm.Commons-TdormEnvironment\]]{#dorm.Commons-TdormEnvironment
label="dorm.Commons-TdormEnvironment"}

TdormEnvironment = (\...);

`deDevelopment`

:   [\[dorm.Commons-deDevelopment\]]{#dorm.Commons-deDevelopment
    label="dorm.Commons-deDevelopment"}

`deTest`

:   [\[dorm.Commons-deTest\]]{#dorm.Commons-deTest
    label="dorm.Commons-deTest"}

`deRelease`

:   [\[dorm.Commons-deRelease\]]{#dorm.Commons-deRelease
    label="dorm.Commons-deRelease"}

### **TdormObjectOwner** {#tdormobjectowner .unnumbered}

### TdormObjectOwner {#tdormobjectowner-1 .unnumbered}

[\[dorm.Commons-TdormObjectOwner\]]{#dorm.Commons-TdormObjectOwner
label="dorm.Commons-TdormObjectOwner"}

TdormObjectOwner = (\...);

`ooItself`

:   [\[dorm.Commons-ooItself\]]{#dorm.Commons-ooItself
    label="dorm.Commons-ooItself"}

`ooParent`

:   [\[dorm.Commons-ooParent\]]{#dorm.Commons-ooParent
    label="dorm.Commons-ooParent"}

### **TdormSaveType** {#tdormsavetype .unnumbered}

### TdormSaveType {#tdormsavetype-1 .unnumbered}

[\[dorm.Commons-TdormSaveType\]]{#dorm.Commons-TdormSaveType
label="dorm.Commons-TdormSaveType"}

TdormSaveType = (\...);

`stAllGraph`

:   [\[dorm.Commons-stAllGraph\]]{#dorm.Commons-stAllGraph
    label="dorm.Commons-stAllGraph"}

`stSingleObject`

:   [\[dorm.Commons-stSingleObject\]]{#dorm.Commons-stSingleObject
    label="dorm.Commons-stSingleObject"}

### **TdormRelations** {#tdormrelations .unnumbered}

### TdormRelations {#tdormrelations-1 .unnumbered}

[\[dorm.Commons-TdormRelations\]]{#dorm.Commons-TdormRelations
label="dorm.Commons-TdormRelations"}

TdormRelations = set of (drBelongsTo, drHasMany, drHasOne, drAll);

Unit dorm.Component.Registrations {#dorm.Component.Registrations}
=================================

Overview
--------

`Register`

:   

Functions and Procedures
------------------------

### **Register** {#register-11 .unnumbered}

### Register {#register-12 .unnumbered}

[\[dorm.Component.Registrations-Register\]]{#dorm.Component.Registrations-Register
label="dorm.Component.Registrations-Register"}

procedure Register;

Unit dorm.Component.Session {#dorm.Component.Session}
===========================

Overview
--------

\[\\texttt{\\begin{ttfamily}TdormSession\\end{ttfamily} Class}\]

:   

Classes, Interfaces, Objects and Records
----------------------------------------

### **TdormSession Class** {#tdormsession-class .unnumbered}

### TdormSession Class {#tdormsession-class-1 .unnumbered}

[\[dorm.Component.Session.TdormSession\]]{#dorm.Component.Session.TdormSession
label="dorm.Component.Session.TdormSession"}

#### **Hierarchy** {#hierarchy-39 .unnumbered}

TdormSession $>$ TComponent

#### **Properties** {#properties-3 .unnumbered}

[\[dorm.Component.Session.TdormSession-UseMappingFile\]]{#dorm.Component.Session.TdormSession-UseMappingFile
label="dorm.Component.Session.TdormSession-UseMappingFile"}

published property UseMappingFile: boolean read FUseMappingFile write
SetUseMappingFile;

[\[dorm.Component.Session.TdormSession-Environment\]]{#dorm.Component.Session.TdormSession-Environment
label="dorm.Component.Session.TdormSession-Environment"}

published property Environment: TdormEnvironment read FEnvironment write
SetEnvironment;

[\[dorm.Component.Session.TdormSession-ConfigFileName\]]{#dorm.Component.Session.TdormSession-ConfigFileName
label="dorm.Component.Session.TdormSession-ConfigFileName"}

published property ConfigFileName: TFileName read FConfigFileName write
SetConfigFileName;

[\[dorm.Component.Session.TdormSession-MappingFileName\]]{#dorm.Component.Session.TdormSession-MappingFileName
label="dorm.Component.Session.TdormSession-MappingFileName"}

published property MappingFileName: TFileName read FMappingFileName
write SetMappingFileName;

[\[dorm.Component.Session.TdormSession-OnBeforePersistObject\]]{#dorm.Component.Session.TdormSession-OnBeforePersistObject
label="dorm.Component.Session.TdormSession-OnBeforePersistObject"}

published property OnBeforePersistObject: TdormSessionPersistEvent read
FOnBeforePersistObject write FOnBeforePersistObject;

events[\[dorm.Component.Session.TdormSession-OnAfterPersistObject\]]{#dorm.Component.Session.TdormSession-OnAfterPersistObject
label="dorm.Component.Session.TdormSession-OnAfterPersistObject"}

published property OnAfterPersistObject: TdormSessionPersistEvent read
FOnAfterPersistObject write FOnAfterPersistObject;

#### **Fields** {#fields-11 .unnumbered}

[\[dorm.Component.Session.TdormSession-FSession\]]{#dorm.Component.Session.TdormSession-FSession
label="dorm.Component.Session.TdormSession-FSession"}

protected FSession: TSession;

#### **Methods** {#methods-35 .unnumbered}

##### Loaded {#loaded .unnumbered}

[\[dorm.Component.Session.TdormSession-Loaded\]]{#dorm.Component.Session.TdormSession-Loaded
label="dorm.Component.Session.TdormSession-Loaded"}

protected procedure Loaded; override;

##### Create {#create-9 .unnumbered}

[\[dorm.Component.Session.TdormSession-Create\]]{#dorm.Component.Session.TdormSession-Create
label="dorm.Component.Session.TdormSession-Create"}

public constructor Create(Aowner: TComponent); override;

##### Open {#open .unnumbered}

[\[dorm.Component.Session.TdormSession-Open\]]{#dorm.Component.Session.TdormSession-Open
label="dorm.Component.Session.TdormSession-Open"}

public procedure Open;

##### Close {#close .unnumbered}

[\[dorm.Component.Session.TdormSession-Close\]]{#dorm.Component.Session.TdormSession-Close
label="dorm.Component.Session.TdormSession-Close"}

public procedure Close;

##### CommitTransaction {#committransaction-2 .unnumbered}

[\[dorm.Component.Session.TdormSession-CommitTransaction\]]{#dorm.Component.Session.TdormSession-CommitTransaction
label="dorm.Component.Session.TdormSession-CommitTransaction"}

public procedure CommitTransaction;

##### CommitAndRestart {#commitandrestart .unnumbered}

[\[dorm.Component.Session.TdormSession-CommitAndRestart\]]{#dorm.Component.Session.TdormSession-CommitAndRestart
label="dorm.Component.Session.TdormSession-CommitAndRestart"}

public procedure CommitAndRestart;

##### RollbackTransaction {#rollbacktransaction-2 .unnumbered}

[\[dorm.Component.Session.TdormSession-RollbackTransaction\]]{#dorm.Component.Session.TdormSession-RollbackTransaction
label="dorm.Component.Session.TdormSession-RollbackTransaction"}

public procedure RollbackTransaction;

##### StartTransaction {#starttransaction-8 .unnumbered}

[\[dorm.Component.Session.TdormSession-StartTransaction\]]{#dorm.Component.Session.TdormSession-StartTransaction
label="dorm.Component.Session.TdormSession-StartTransaction"}

public procedure StartTransaction;

##### GetInternalSession {#getinternalsession .unnumbered}

[\[dorm.Component.Session.TdormSession-GetInternalSession\]]{#dorm.Component.Session.TdormSession-GetInternalSession
label="dorm.Component.Session.TdormSession-GetInternalSession"}

public function GetInternalSession: TSession;

##### Persist {#persist-1 .unnumbered}

[\[dorm.Component.Session.TdormSession-Persist\]]{#dorm.Component.Session.TdormSession-Persist
label="dorm.Component.Session.TdormSession-Persist"}

public procedure Persist(AObject: TObject);

some methods published from the internal session

##### PersistCollection {#persistcollection-2 .unnumbered}

[\[dorm.Component.Session.TdormSession-PersistCollection\]]{#dorm.Component.Session.TdormSession-PersistCollection
label="dorm.Component.Session.TdormSession-PersistCollection"}

public procedure PersistCollection(ACollection: TObject);

##### GetObjectStatus {#getobjectstatus-1 .unnumbered}

[\[dorm.Component.Session.TdormSession-GetObjectStatus\]]{#dorm.Component.Session.TdormSession-GetObjectStatus
label="dorm.Component.Session.TdormSession-GetObjectStatus"}

public function GetObjectStatus(AObject: TObject): TdormObjectStatus;

##### IsObjectStatusAvailable {#isobjectstatusavailable-1 .unnumbered}

[\[dorm.Component.Session.TdormSession-IsObjectStatusAvailable\]]{#dorm.Component.Session.TdormSession-IsObjectStatusAvailable
label="dorm.Component.Session.TdormSession-IsObjectStatusAvailable"}

public function IsObjectStatusAvailable(AObject: TObject): boolean;

##### SetObjectStatus {#setobjectstatus-1 .unnumbered}

[\[dorm.Component.Session.TdormSession-SetObjectStatus\]]{#dorm.Component.Session.TdormSession-SetObjectStatus
label="dorm.Component.Session.TdormSession-SetObjectStatus"}

public procedure SetObjectStatus(AObject: TObject; AStatus:
TdormObjectStatus; ARaiseExceptionIfNotExists: boolean = true);

##### IsDirty {#isdirty-1 .unnumbered}

[\[dorm.Component.Session.TdormSession-IsDirty\]]{#dorm.Component.Session.TdormSession-IsDirty
label="dorm.Component.Session.TdormSession-IsDirty"}

public function IsDirty(AObject: TObject): boolean;

##### IsClean {#isclean-1 .unnumbered}

[\[dorm.Component.Session.TdormSession-IsClean\]]{#dorm.Component.Session.TdormSession-IsClean
label="dorm.Component.Session.TdormSession-IsClean"}

public function IsClean(AObject: TObject): boolean;

##### IsUnknown {#isunknown-1 .unnumbered}

[\[dorm.Component.Session.TdormSession-IsUnknown\]]{#dorm.Component.Session.TdormSession-IsUnknown
label="dorm.Component.Session.TdormSession-IsUnknown"}

public function IsUnknown(AObject: TObject): boolean;

##### LoadRelations {#loadrelations-1 .unnumbered}

[\[dorm.Component.Session.TdormSession-LoadRelations\]]{#dorm.Component.Session.TdormSession-LoadRelations
label="dorm.Component.Session.TdormSession-LoadRelations"}

public procedure LoadRelations(AObject: TObject; ARelationsSet:
TdormRelations = \[drBelongsTo, drHasMany, drHasOne\] ); overload;

##### LoadRelationsForEachElement {#loadrelationsforeachelement-1 .unnumbered}

[\[dorm.Component.Session.TdormSession-LoadRelationsForEachElement\]]{#dorm.Component.Session.TdormSession-LoadRelationsForEachElement
label="dorm.Component.Session.TdormSession-LoadRelationsForEachElement"}

public procedure LoadRelationsForEachElement(AList: TObject;
ARelationsSet: TdormRelations = \[drBelongsTo, drHasMany, drHasOne\] );
overload;

##### Load {#load-17 .unnumbered}

[\[dorm.Component.Session.TdormSession-Load\]]{#dorm.Component.Session.TdormSession-Load
label="dorm.Component.Session.TdormSession-Load"}

public function Load$<$T: class$>$(const Value: TValue): T; overload;

Load 0 or 1 object by OID (first parameter). The Session will create and
returned object of type $<$T$>$

##### Load {#load-18 .unnumbered}

[\[dorm.Component.Session.TdormSession-Load\]]{#dorm.Component.Session.TdormSession-Load
label="dorm.Component.Session.TdormSession-Load"}

public function Load$<$T: class$>$(const Value: TValue; AObject:
TObject) : boolean; overload;

Load 0 or 1 object by OID (first parameter). The Session doesn't create
the object, just fill the instance passed on second parameter. This
function return true if the OID was found in database.

##### Load {#load-19 .unnumbered}

[\[dorm.Component.Session.TdormSession-Load\]]{#dorm.Component.Session.TdormSession-Load
label="dorm.Component.Session.TdormSession-Load"}

public function Load$<$T: class$>$(ACriteria: ICriteria): T; overload;

Load 0 or 1 object by Criteria. The Session will create and returned
object of type $<$T$>$

##### LoadList {#loadlist-8 .unnumbered}

[\[dorm.Component.Session.TdormSession-LoadList\]]{#dorm.Component.Session.TdormSession-LoadList
label="dorm.Component.Session.TdormSession-LoadList"}

public procedure LoadList$<$T: class$>$(Criteria: ICriteria; AObject:
TObject); overload;

Load all the objects that satisfy the Criteria. The Session will fill
the list (ducktype) passed on 2nd parameter with objects of type $<$T$>$

##### LoadList {#loadlist-9 .unnumbered}

[\[dorm.Component.Session.TdormSession-LoadList\]]{#dorm.Component.Session.TdormSession-LoadList
label="dorm.Component.Session.TdormSession-LoadList"}

public function LoadList$<$T: class$>$(Criteria: ICriteria = nil):
TObjectList$<$T$>$; overload;

Load all the objects that satisfy the Criteria. The Session will create
and return a TObjectList with objects of type $<$T$>$

##### EnableLazyLoad {#enablelazyload-1 .unnumbered}

[\[dorm.Component.Session.TdormSession-EnableLazyLoad\]]{#dorm.Component.Session.TdormSession-EnableLazyLoad
label="dorm.Component.Session.TdormSession-EnableLazyLoad"}

public procedure EnableLazyLoad(AClass: TClass; const APropertyName:
string);

##### DisableLazyLoad {#disablelazyload-1 .unnumbered}

[\[dorm.Component.Session.TdormSession-DisableLazyLoad\]]{#dorm.Component.Session.TdormSession-DisableLazyLoad
label="dorm.Component.Session.TdormSession-DisableLazyLoad"}

public procedure DisableLazyLoad(AClass: TClass; const APropertyName:
string);

##### Count {#count-9 .unnumbered}

[\[dorm.Component.Session.TdormSession-Count\]]{#dorm.Component.Session.TdormSession-Count
label="dorm.Component.Session.TdormSession-Count"}

public function Count(AClassType: TClass): Int64;

##### DeleteAll {#deleteall-6 .unnumbered}

[\[dorm.Component.Session.TdormSession-DeleteAll\]]{#dorm.Component.Session.TdormSession-DeleteAll
label="dorm.Component.Session.TdormSession-DeleteAll"}

public procedure DeleteAll(AClassType: TClass);

Unit dorm.Component.SessionComponentEditor {#dorm.Component.SessionComponentEditor}
==========================================

Overview
--------

\[\\texttt{\\begin{ttfamily}TdormSessionEditor\\end{ttfamily} Class}\]

:   

Classes, Interfaces, Objects and Records
----------------------------------------

### **TdormSessionEditor Class** {#tdormsessioneditor-class .unnumbered}

### TdormSessionEditor Class {#tdormsessioneditor-class-1 .unnumbered}

[\[dorm.Component.SessionComponentEditor.TdormSessionEditor\]]{#dorm.Component.SessionComponentEditor.TdormSessionEditor
label="dorm.Component.SessionComponentEditor.TdormSessionEditor"}

#### **Hierarchy** {#hierarchy-40 .unnumbered}

TdormSessionEditor $>$ TComponentEditor

#### **Methods** {#methods-36 .unnumbered}

##### InitConfigFile {#initconfigfile .unnumbered}

[\[dorm.Component.SessionComponentEditor.TdormSessionEditor-InitConfigFile\]]{#dorm.Component.SessionComponentEditor.TdormSessionEditor-InitConfigFile
label="dorm.Component.SessionComponentEditor.TdormSessionEditor-InitConfigFile"}

protected procedure InitConfigFile(const FileName: String);

##### GetVerbCount {#getverbcount .unnumbered}

[\[dorm.Component.SessionComponentEditor.TdormSessionEditor-GetVerbCount\]]{#dorm.Component.SessionComponentEditor.TdormSessionEditor-GetVerbCount
label="dorm.Component.SessionComponentEditor.TdormSessionEditor-GetVerbCount"}

public function GetVerbCount: Integer; override;

##### GetVerb {#getverb .unnumbered}

[\[dorm.Component.SessionComponentEditor.TdormSessionEditor-GetVerb\]]{#dorm.Component.SessionComponentEditor.TdormSessionEditor-GetVerb
label="dorm.Component.SessionComponentEditor.TdormSessionEditor-GetVerb"}

public function GetVerb(Index: Integer): string; override;

##### ExecuteVerb {#executeverb .unnumbered}

[\[dorm.Component.SessionComponentEditor.TdormSessionEditor-ExecuteVerb\]]{#dorm.Component.SessionComponentEditor.TdormSessionEditor-ExecuteVerb
label="dorm.Component.SessionComponentEditor.TdormSessionEditor-ExecuteVerb"}

public procedure ExecuteVerb(Index: Integer); override;

Unit dorm.Configuration {#dorm.Configuration}
=======================

Description
-----------

\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*
Copyright 2010-2016 Daniele Teti

Licensed under the Apache License, Version 2.0 (the \"License\"); you
may not use this file except in compliance with the License. You may
obtain a copy of the License at

<http://www.apache.org/licenses/LICENSE-2.0>

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an \"AS IS\" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.
\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*

Overview
--------

\[\\texttt{\\begin{ttfamily}TdormEnvironment\\end{ttfamily} Record}\]

:   

\[\\texttt{\\begin{ttfamily}TdormConfiguration\\end{ttfamily} Class}\]

:   

Classes, Interfaces, Objects and Records
----------------------------------------

### **TdormEnvironment Record** {#tdormenvironment-record .unnumbered}

### TdormEnvironment Record {#tdormenvironment-record-1 .unnumbered}

[\[dorm.Configuration.TdormEnvironment\]]{#dorm.Configuration.TdormEnvironment
label="dorm.Configuration.TdormEnvironment"}

#### **Fields** {#fields-12 .unnumbered}

[\[dorm.Configuration.TdormEnvironment-Environment\]]{#dorm.Configuration.TdormEnvironment-Environment
label="dorm.Configuration.TdormEnvironment-Environment"}

Environment: TdormEnvironmentType;

[\[dorm.Configuration.TdormEnvironment-EnvironmentName\]]{#dorm.Configuration.TdormEnvironment-EnvironmentName
label="dorm.Configuration.TdormEnvironment-EnvironmentName"}

EnvironmentName: string;

[\[dorm.Configuration.TdormEnvironment-DatabaseAdapter\]]{#dorm.Configuration.TdormEnvironment-DatabaseAdapter
label="dorm.Configuration.TdormEnvironment-DatabaseAdapter"}

DatabaseAdapter: string;

[\[dorm.Configuration.TdormEnvironment-Password\]]{#dorm.Configuration.TdormEnvironment-Password
label="dorm.Configuration.TdormEnvironment-Password"}

Password: String;

[\[dorm.Configuration.TdormEnvironment-HostName\]]{#dorm.Configuration.TdormEnvironment-HostName
label="dorm.Configuration.TdormEnvironment-HostName"}

HostName: String;

[\[dorm.Configuration.TdormEnvironment-UserName\]]{#dorm.Configuration.TdormEnvironment-UserName
label="dorm.Configuration.TdormEnvironment-UserName"}

UserName: String;

[\[dorm.Configuration.TdormEnvironment-DBConnectionString\]]{#dorm.Configuration.TdormEnvironment-DBConnectionString
label="dorm.Configuration.TdormEnvironment-DBConnectionString"}

DBConnectionString: String;

[\[dorm.Configuration.TdormEnvironment-KeyType\]]{#dorm.Configuration.TdormEnvironment-KeyType
label="dorm.Configuration.TdormEnvironment-KeyType"}

KeyType: string;

[\[dorm.Configuration.TdormEnvironment-KeysGenerator\]]{#dorm.Configuration.TdormEnvironment-KeysGenerator
label="dorm.Configuration.TdormEnvironment-KeysGenerator"}

KeysGenerator: String;

[\[dorm.Configuration.TdormEnvironment-NullKeyValue\]]{#dorm.Configuration.TdormEnvironment-NullKeyValue
label="dorm.Configuration.TdormEnvironment-NullKeyValue"}

NullKeyValue: TValue;

[\[dorm.Configuration.TdormEnvironment-Active\]]{#dorm.Configuration.TdormEnvironment-Active
label="dorm.Configuration.TdormEnvironment-Active"}

Active: boolean;

#### **Methods** {#methods-37 .unnumbered}

##### ParseEnvironmentConfiguration {#parseenvironmentconfiguration .unnumbered}

[\[dorm.Configuration.TdormEnvironment-ParseEnvironmentConfiguration\]]{#dorm.Configuration.TdormEnvironment-ParseEnvironmentConfiguration
label="dorm.Configuration.TdormEnvironment-ParseEnvironmentConfiguration"}

procedure ParseEnvironmentConfiguration(json: ISuperObject; envType:
TdormEnvironmentType; envName: string);

### **TdormConfiguration Class** {#tdormconfiguration-class .unnumbered}

### TdormConfiguration Class {#tdormconfiguration-class-1 .unnumbered}

[\[dorm.Configuration.TdormConfiguration\]]{#dorm.Configuration.TdormConfiguration
label="dorm.Configuration.TdormConfiguration"}

#### **Hierarchy** {#hierarchy-41 .unnumbered}

TdormConfiguration $>$ TObject

#### **Properties** {#properties-4 .unnumbered}

[\[dorm.Configuration.TdormConfiguration-LogClass\]]{#dorm.Configuration.TdormConfiguration-LogClass
label="dorm.Configuration.TdormConfiguration-LogClass"}

public property LogClass: string read FLogClass;

[\[dorm.Configuration.TdormConfiguration-Mapping\]]{#dorm.Configuration.TdormConfiguration-Mapping
label="dorm.Configuration.TdormConfiguration-Mapping"}

public property Mapping: ISuperObject read FMapping;

[\[dorm.Configuration.TdormConfiguration-PersistentClasses\]]{#dorm.Configuration.TdormConfiguration-PersistentClasses
label="dorm.Configuration.TdormConfiguration-PersistentClasses"}

public property PersistentClasses: TList$<$String$>$ read
FPersistentClasses;

[\[dorm.Configuration.TdormConfiguration-Environment\]]{#dorm.Configuration.TdormConfiguration-Environment
label="dorm.Configuration.TdormConfiguration-Environment"}

public property Environment: TdormEnvironment read FEnvironment;

#### **Methods** {#methods-38 .unnumbered}

##### Create {#create-10 .unnumbered}

[\[dorm.Configuration.TdormConfiguration-Create\]]{#dorm.Configuration.TdormConfiguration-Create
label="dorm.Configuration.TdormConfiguration-Create"}

public constructor Create(TextReader: TTextReader; envType:
TdormEnvironmentType);

##### Destroy {#destroy-11 .unnumbered}

[\[dorm.Configuration.TdormConfiguration-Destroy\]]{#dorm.Configuration.TdormConfiguration-Destroy
label="dorm.Configuration.TdormConfiguration-Destroy"}

public destructor Destroy; override;

Types
-----

### **TdormEnvironmentType** {#tdormenvironmenttype .unnumbered}

### TdormEnvironmentType {#tdormenvironmenttype-1 .unnumbered}

[\[dorm.Configuration-TdormEnvironmentType\]]{#dorm.Configuration-TdormEnvironmentType
label="dorm.Configuration-TdormEnvironmentType"}

TdormEnvironmentType = (\...);

`etDevelopment`

:   [\[dorm.Configuration-etDevelopment\]]{#dorm.Configuration-etDevelopment
    label="dorm.Configuration-etDevelopment"}

`etTest`

:   [\[dorm.Configuration-etTest\]]{#dorm.Configuration-etTest
    label="dorm.Configuration-etTest"}

`etRelease`

:   [\[dorm.Configuration-etRelease\]]{#dorm.Configuration-etRelease
    label="dorm.Configuration-etRelease"}

Unit dorm.Core.IdentityMap {#dorm.Core.IdentityMap}
==========================

Description
-----------

\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*
Copyright 2010-2015 Daniele Teti

Licensed under the Apache License, Version 2.0 (the \"License\"); you
may not use this file except in compliance with the License. You may
obtain a copy of the License at

<http://www.apache.org/licenses/LICENSE-2.0>

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an \"AS IS\" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.
\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*

Overview
--------

\[\\texttt{\\begin{ttfamily}TIdentityMapValue\\end{ttfamily} Class}\]

:   

\[\\texttt{\\begin{ttfamily}TIdentityMap\\end{ttfamily} Class}\]

:   

Classes, Interfaces, Objects and Records
----------------------------------------

### **TIdentityMapValue Class** {#tidentitymapvalue-class .unnumbered}

### TIdentityMapValue Class {#tidentitymapvalue-class-1 .unnumbered}

[\[dorm.Core.IdentityMap.TIdentityMapValue\]]{#dorm.Core.IdentityMap.TIdentityMapValue
label="dorm.Core.IdentityMap.TIdentityMapValue"}

#### **Hierarchy** {#hierarchy-42 .unnumbered}

TIdentityMapValue $>$ TObject

#### **Fields** {#fields-13 .unnumbered}

[\[dorm.Core.IdentityMap.TIdentityMapValue-FObject\]]{#dorm.Core.IdentityMap.TIdentityMapValue-FObject
label="dorm.Core.IdentityMap.TIdentityMapValue-FObject"}

public FObject: TObject;

[\[dorm.Core.IdentityMap.TIdentityMapValue-FObjectOwner\]]{#dorm.Core.IdentityMap.TIdentityMapValue-FObjectOwner
label="dorm.Core.IdentityMap.TIdentityMapValue-FObjectOwner"}

public FObjectOwner: TdormObjectOwner;

#### **Methods** {#methods-39 .unnumbered}

##### Create {#create-11 .unnumbered}

[\[dorm.Core.IdentityMap.TIdentityMapValue-Create\]]{#dorm.Core.IdentityMap.TIdentityMapValue-Create
label="dorm.Core.IdentityMap.TIdentityMapValue-Create"}

public constructor Create(AObject: TObject; AObjectOwner:
TdormObjectOwner);

##### Destroy {#destroy-12 .unnumbered}

[\[dorm.Core.IdentityMap.TIdentityMapValue-Destroy\]]{#dorm.Core.IdentityMap.TIdentityMapValue-Destroy
label="dorm.Core.IdentityMap.TIdentityMapValue-Destroy"}

public destructor Destroy; override;

### **TIdentityMap Class** {#tidentitymap-class .unnumbered}

### TIdentityMap Class {#tidentitymap-class-1 .unnumbered}

[\[dorm.Core.IdentityMap.TIdentityMap\]]{#dorm.Core.IdentityMap.TIdentityMap
label="dorm.Core.IdentityMap.TIdentityMap"}

#### **Hierarchy** {#hierarchy-43 .unnumbered}

TIdentityMap $>$ TObject

#### **Methods** {#methods-40 .unnumbered}

##### GetOIDIdentity {#getoididentity .unnumbered}

[\[dorm.Core.IdentityMap.TIdentityMap-GetOIDIdentity\]]{#dorm.Core.IdentityMap.TIdentityMap-GetOIDIdentity
label="dorm.Core.IdentityMap.TIdentityMap-GetOIDIdentity"}

public function GetOIDIdentity(const Value: string; out AObject:
TObject): boolean;

##### AddIdentity {#addidentity .unnumbered}

[\[dorm.Core.IdentityMap.TIdentityMap-AddIdentity\]]{#dorm.Core.IdentityMap.TIdentityMap-AddIdentity
label="dorm.Core.IdentityMap.TIdentityMap-AddIdentity"}

public procedure AddIdentity(AObject: TObject; OID: string; AOwner:
TdormObjectOwner = ooItself);

##### RemoveIdentity {#removeidentity .unnumbered}

[\[dorm.Core.IdentityMap.TIdentityMap-RemoveIdentity\]]{#dorm.Core.IdentityMap.TIdentityMap-RemoveIdentity
label="dorm.Core.IdentityMap.TIdentityMap-RemoveIdentity"}

public procedure RemoveIdentity(OID: string);

##### IsLoadedObject {#isloadedobject .unnumbered}

[\[dorm.Core.IdentityMap.TIdentityMap-IsLoadedObject\]]{#dorm.Core.IdentityMap.TIdentityMap-IsLoadedObject
label="dorm.Core.IdentityMap.TIdentityMap-IsLoadedObject"}

public function IsLoadedObject(OID: string): boolean;

##### Extract {#extract .unnumbered}

[\[dorm.Core.IdentityMap.TIdentityMap-Extract\]]{#dorm.Core.IdentityMap.TIdentityMap-Extract
label="dorm.Core.IdentityMap.TIdentityMap-Extract"}

public procedure Extract(OID: string);

##### Create {#create-12 .unnumbered}

[\[dorm.Core.IdentityMap.TIdentityMap-Create\]]{#dorm.Core.IdentityMap.TIdentityMap-Create
label="dorm.Core.IdentityMap.TIdentityMap-Create"}

public constructor Create;

##### Destroy {#destroy-13 .unnumbered}

[\[dorm.Core.IdentityMap.TIdentityMap-Destroy\]]{#dorm.Core.IdentityMap.TIdentityMap-Destroy
label="dorm.Core.IdentityMap.TIdentityMap-Destroy"}

public destructor Destroy; override;

##### Clear {#clear-3 .unnumbered}

[\[dorm.Core.IdentityMap.TIdentityMap-Clear\]]{#dorm.Core.IdentityMap.TIdentityMap-Clear
label="dorm.Core.IdentityMap.TIdentityMap-Clear"}

public procedure Clear;

Unit dorm.Filters {#dorm.Filters}
=================

Overview
--------

\[\\texttt{\\begin{ttfamily}ICriteriaItem\\end{ttfamily} Interface}\]

:   

\[\\texttt{\\begin{ttfamily}ICriteria\\end{ttfamily} Interface}\]

:   

\[\\texttt{\\begin{ttfamily}ICustomCriteria\\end{ttfamily} Interface}\]

:   

\[\\texttt{\\begin{ttfamily}TdormCriteria\\end{ttfamily} Class}\]

:   

\[\\texttt{\\begin{ttfamily}TdormCriteriaItem\\end{ttfamily} Class}\]

:   

\[\\texttt{\\begin{ttfamily}TSimpleFinder\\end{ttfamily} Class}\]

:   

```{=html}
<!-- -->
```

`NewCriteria`

:   

`NewCriteria`

:   

Classes, Interfaces, Objects and Records
----------------------------------------

### **ICriteriaItem Interface** {#icriteriaitem-interface .unnumbered}

### ICriteriaItem Interface {#icriteriaitem-interface-1 .unnumbered}

[\[dorm.Filters.ICriteriaItem\]]{#dorm.Filters.ICriteriaItem
label="dorm.Filters.ICriteriaItem"}

#### **Hierarchy** {#hierarchy-44 .unnumbered}

ICriteriaItem $>$ IInterface

#### **Methods** {#methods-41 .unnumbered}

##### SetAttribute {#setattribute .unnumbered}

[\[dorm.Filters.ICriteriaItem-SetAttribute\]]{#dorm.Filters.ICriteriaItem-SetAttribute
label="dorm.Filters.ICriteriaItem-SetAttribute"}

public procedure SetAttribute(const Value: string);

##### SetCompareOperator {#setcompareoperator .unnumbered}

[\[dorm.Filters.ICriteriaItem-SetCompareOperator\]]{#dorm.Filters.ICriteriaItem-SetCompareOperator
label="dorm.Filters.ICriteriaItem-SetCompareOperator"}

public procedure SetCompareOperator(const Value: TdormCompareOperator);

##### SetValue {#setvalue .unnumbered}

[\[dorm.Filters.ICriteriaItem-SetValue\]]{#dorm.Filters.ICriteriaItem-SetValue
label="dorm.Filters.ICriteriaItem-SetValue"}

public procedure SetValue(const Value: TValue);

##### SetLogicRelation {#setlogicrelation .unnumbered}

[\[dorm.Filters.ICriteriaItem-SetLogicRelation\]]{#dorm.Filters.ICriteriaItem-SetLogicRelation
label="dorm.Filters.ICriteriaItem-SetLogicRelation"}

public procedure SetLogicRelation(const Value: TdormLogicRelation);

##### GetLogicRelation {#getlogicrelation .unnumbered}

[\[dorm.Filters.ICriteriaItem-GetLogicRelation\]]{#dorm.Filters.ICriteriaItem-GetLogicRelation
label="dorm.Filters.ICriteriaItem-GetLogicRelation"}

public function GetLogicRelation: TdormLogicRelation;

##### GetCompareOperator {#getcompareoperator .unnumbered}

[\[dorm.Filters.ICriteriaItem-GetCompareOperator\]]{#dorm.Filters.ICriteriaItem-GetCompareOperator
label="dorm.Filters.ICriteriaItem-GetCompareOperator"}

public function GetCompareOperator: TdormCompareOperator;

##### GetValue {#getvalue .unnumbered}

[\[dorm.Filters.ICriteriaItem-GetValue\]]{#dorm.Filters.ICriteriaItem-GetValue
label="dorm.Filters.ICriteriaItem-GetValue"}

public function GetValue: TValue;

##### GetAttribute {#getattribute .unnumbered}

[\[dorm.Filters.ICriteriaItem-GetAttribute\]]{#dorm.Filters.ICriteriaItem-GetAttribute
label="dorm.Filters.ICriteriaItem-GetAttribute"}

public function GetAttribute: String;

### **ICriteria Interface** {#icriteria-interface .unnumbered}

### ICriteria Interface {#icriteria-interface-1 .unnumbered}

[\[dorm.Filters.ICriteria\]]{#dorm.Filters.ICriteria
label="dorm.Filters.ICriteria"}

#### **Hierarchy** {#hierarchy-45 .unnumbered}

ICriteria $>$

ICriteriaItem

([\[dorm.Filters.ICriteriaItem\]](#dorm.Filters.ICriteriaItem){reference-type="ref"
reference="dorm.Filters.ICriteriaItem"}) $>$ IInterface

#### **Methods** {#methods-42 .unnumbered}

##### Clear {#clear-4 .unnumbered}

[\[dorm.Filters.ICriteria-Clear\]]{#dorm.Filters.ICriteria-Clear
label="dorm.Filters.ICriteria-Clear"}

public procedure Clear;

##### \_Or {#or .unnumbered}

[\[dorm.Filters.ICriteria-\_Or\]]{#dorm.Filters.ICriteria-_Or
label="dorm.Filters.ICriteria-_Or"}

public function \_Or(Criteria: ICriteria): ICriteria; overload;

##### \_And {#and .unnumbered}

[\[dorm.Filters.ICriteria-\_And\]]{#dorm.Filters.ICriteria-_And
label="dorm.Filters.ICriteria-_And"}

public function \_And(Criteria: ICriteria): ICriteria; overload;

##### \_Or {#or-1 .unnumbered}

[\[dorm.Filters.ICriteria-\_Or\]]{#dorm.Filters.ICriteria-_Or
label="dorm.Filters.ICriteria-_Or"}

public function \_Or(const Attribute: string; CompareOperator:
TdormCompareOperator; Value: TValue) : ICriteria; overload;

##### \_And {#and-1 .unnumbered}

[\[dorm.Filters.ICriteria-\_And\]]{#dorm.Filters.ICriteria-_And
label="dorm.Filters.ICriteria-_And"}

public function \_And(const Attribute: string; CompareOperator:
TdormCompareOperator; Value: TValue) : ICriteria; overload;

##### Count {#count-10 .unnumbered}

[\[dorm.Filters.ICriteria-Count\]]{#dorm.Filters.ICriteria-Count
label="dorm.Filters.ICriteria-Count"}

public function Count: Integer;

##### GetCriteria {#getcriteria .unnumbered}

[\[dorm.Filters.ICriteria-GetCriteria\]]{#dorm.Filters.ICriteria-GetCriteria
label="dorm.Filters.ICriteria-GetCriteria"}

public function GetCriteria(const index: Integer): ICriteria;

### **ICustomCriteria Interface** {#icustomcriteria-interface .unnumbered}

### ICustomCriteria Interface {#icustomcriteria-interface-1 .unnumbered}

[\[dorm.Filters.ICustomCriteria\]]{#dorm.Filters.ICustomCriteria
label="dorm.Filters.ICustomCriteria"}

#### **Hierarchy** {#hierarchy-46 .unnumbered}

ICustomCriteria $>$

ICriteria

([\[dorm.Filters.ICriteria\]](#dorm.Filters.ICriteria){reference-type="ref"
reference="dorm.Filters.ICriteria"}) $>$

ICriteriaItem

([\[dorm.Filters.ICriteriaItem\]](#dorm.Filters.ICriteriaItem){reference-type="ref"
reference="dorm.Filters.ICriteriaItem"}) $>$ IInterface

#### **Methods** {#methods-43 .unnumbered}

##### GetSQL {#getsql-1 .unnumbered}

[\[dorm.Filters.ICustomCriteria-GetSQL\]]{#dorm.Filters.ICustomCriteria-GetSQL
label="dorm.Filters.ICustomCriteria-GetSQL"}

public function GetSQL: string;

##### GetItemClassInfo {#getitemclassinfo .unnumbered}

[\[dorm.Filters.ICustomCriteria-GetItemClassInfo\]]{#dorm.Filters.ICustomCriteria-GetItemClassInfo
label="dorm.Filters.ICustomCriteria-GetItemClassInfo"}

public function GetItemClassInfo: PTypeInfo;

### **TdormCriteria Class** {#tdormcriteria-class .unnumbered}

### TdormCriteria Class {#tdormcriteria-class-1 .unnumbered}

[\[dorm.Filters.TdormCriteria\]]{#dorm.Filters.TdormCriteria
label="dorm.Filters.TdormCriteria"}

#### **Hierarchy** {#hierarchy-47 .unnumbered}

TdormCriteria $>$ TInterfacedObject

#### **Methods** {#methods-44 .unnumbered}

##### Create {#create-13 .unnumbered}

[\[dorm.Filters.TdormCriteria-Create\]]{#dorm.Filters.TdormCriteria-Create
label="dorm.Filters.TdormCriteria-Create"}

public constructor Create; overload; virtual;

##### Create {#create-14 .unnumbered}

[\[dorm.Filters.TdormCriteria-Create\]]{#dorm.Filters.TdormCriteria-Create
label="dorm.Filters.TdormCriteria-Create"}

public constructor Create(const Attribute: string; CompareOperator:
TdormCompareOperator; Value: TValue); overload; virtual;

##### Create {#create-15 .unnumbered}

[\[dorm.Filters.TdormCriteria-Create\]]{#dorm.Filters.TdormCriteria-Create
label="dorm.Filters.TdormCriteria-Create"}

public constructor Create(Criteria: ICriteria); overload; virtual;

##### Destroy {#destroy-14 .unnumbered}

[\[dorm.Filters.TdormCriteria-Destroy\]]{#dorm.Filters.TdormCriteria-Destroy
label="dorm.Filters.TdormCriteria-Destroy"}

public destructor Destroy; override;

##### Clear {#clear-5 .unnumbered}

[\[dorm.Filters.TdormCriteria-Clear\]]{#dorm.Filters.TdormCriteria-Clear
label="dorm.Filters.TdormCriteria-Clear"}

public procedure Clear;

ICriteria

##### \_Or {#or-2 .unnumbered}

[\[dorm.Filters.TdormCriteria-\_Or\]]{#dorm.Filters.TdormCriteria-_Or
label="dorm.Filters.TdormCriteria-_Or"}

public function \_Or(Criteria: ICriteria): ICriteria; overload;

##### \_And {#and-2 .unnumbered}

[\[dorm.Filters.TdormCriteria-\_And\]]{#dorm.Filters.TdormCriteria-_And
label="dorm.Filters.TdormCriteria-_And"}

public function \_And(Criteria: ICriteria): ICriteria; overload;

##### \_Or {#or-3 .unnumbered}

[\[dorm.Filters.TdormCriteria-\_Or\]]{#dorm.Filters.TdormCriteria-_Or
label="dorm.Filters.TdormCriteria-_Or"}

public function \_Or(const Attribute: string; CompareOperator:
TdormCompareOperator; Value: TValue) : ICriteria; overload;

##### \_And {#and-3 .unnumbered}

[\[dorm.Filters.TdormCriteria-\_And\]]{#dorm.Filters.TdormCriteria-_And
label="dorm.Filters.TdormCriteria-_And"}

public function \_And(const Attribute: string; CompareOperator:
TdormCompareOperator; Value: TValue) : ICriteria; overload;

##### Count {#count-11 .unnumbered}

[\[dorm.Filters.TdormCriteria-Count\]]{#dorm.Filters.TdormCriteria-Count
label="dorm.Filters.TdormCriteria-Count"}

public function Count: Integer;

##### GetCriteria {#getcriteria-1 .unnumbered}

[\[dorm.Filters.TdormCriteria-GetCriteria\]]{#dorm.Filters.TdormCriteria-GetCriteria
label="dorm.Filters.TdormCriteria-GetCriteria"}

public function GetCriteria(const index: Integer): ICriteria;

##### NewCriteria {#newcriteria .unnumbered}

[\[dorm.Filters.TdormCriteria-NewCriteria\]]{#dorm.Filters.TdormCriteria-NewCriteria
label="dorm.Filters.TdormCriteria-NewCriteria"}

public class function NewCriteria(const Attribute: string;
CompareOperator: TdormCompareOperator; Value: TValue): ICriteria;
overload;

##### NewCriteria {#newcriteria-1 .unnumbered}

[\[dorm.Filters.TdormCriteria-NewCriteria\]]{#dorm.Filters.TdormCriteria-NewCriteria
label="dorm.Filters.TdormCriteria-NewCriteria"}

public class function NewCriteria(Criteria: ICriteria): ICriteria;
overload;

##### SetAttribute {#setattribute-1 .unnumbered}

[\[dorm.Filters.TdormCriteria-SetAttribute\]]{#dorm.Filters.TdormCriteria-SetAttribute
label="dorm.Filters.TdormCriteria-SetAttribute"}

public procedure SetAttribute(const Value: string);

ICriteriaItem

##### SetCompareOperator {#setcompareoperator-1 .unnumbered}

[\[dorm.Filters.TdormCriteria-SetCompareOperator\]]{#dorm.Filters.TdormCriteria-SetCompareOperator
label="dorm.Filters.TdormCriteria-SetCompareOperator"}

public procedure SetCompareOperator(const Value: TdormCompareOperator);

##### SetValue {#setvalue-1 .unnumbered}

[\[dorm.Filters.TdormCriteria-SetValue\]]{#dorm.Filters.TdormCriteria-SetValue
label="dorm.Filters.TdormCriteria-SetValue"}

public procedure SetValue(const Value: TValue);

##### SetLogicRelation {#setlogicrelation-1 .unnumbered}

[\[dorm.Filters.TdormCriteria-SetLogicRelation\]]{#dorm.Filters.TdormCriteria-SetLogicRelation
label="dorm.Filters.TdormCriteria-SetLogicRelation"}

public procedure SetLogicRelation(const Value: TdormLogicRelation);

##### GetLogicRelation {#getlogicrelation-1 .unnumbered}

[\[dorm.Filters.TdormCriteria-GetLogicRelation\]]{#dorm.Filters.TdormCriteria-GetLogicRelation
label="dorm.Filters.TdormCriteria-GetLogicRelation"}

public function GetLogicRelation: TdormLogicRelation;

##### GetCompareOperator {#getcompareoperator-1 .unnumbered}

[\[dorm.Filters.TdormCriteria-GetCompareOperator\]]{#dorm.Filters.TdormCriteria-GetCompareOperator
label="dorm.Filters.TdormCriteria-GetCompareOperator"}

public function GetCompareOperator: TdormCompareOperator;

##### GetValue {#getvalue-1 .unnumbered}

[\[dorm.Filters.TdormCriteria-GetValue\]]{#dorm.Filters.TdormCriteria-GetValue
label="dorm.Filters.TdormCriteria-GetValue"}

public function GetValue: TValue;

##### GetAttribute {#getattribute-1 .unnumbered}

[\[dorm.Filters.TdormCriteria-GetAttribute\]]{#dorm.Filters.TdormCriteria-GetAttribute
label="dorm.Filters.TdormCriteria-GetAttribute"}

public function GetAttribute: string;

### **TdormCriteriaItem Class** {#tdormcriteriaitem-class .unnumbered}

### TdormCriteriaItem Class {#tdormcriteriaitem-class-1 .unnumbered}

[\[dorm.Filters.TdormCriteriaItem\]]{#dorm.Filters.TdormCriteriaItem
label="dorm.Filters.TdormCriteriaItem"}

#### **Hierarchy** {#hierarchy-48 .unnumbered}

TdormCriteriaItem $>$

TdormCriteria

([\[dorm.Filters.TdormCriteria\]](#dorm.Filters.TdormCriteria){reference-type="ref"
reference="dorm.Filters.TdormCriteria"}) $>$ TInterfacedObject

#### **Properties** {#properties-5 .unnumbered}

[\[dorm.Filters.TdormCriteriaItem-Attribute\]]{#dorm.Filters.TdormCriteriaItem-Attribute
label="dorm.Filters.TdormCriteriaItem-Attribute"}

public property Attribute: string read FAttribute write SetAttribute;

[\[dorm.Filters.TdormCriteriaItem-CompareOperator\]]{#dorm.Filters.TdormCriteriaItem-CompareOperator
label="dorm.Filters.TdormCriteriaItem-CompareOperator"}

public property CompareOperator: TdormCompareOperator read
FCompareOperator write SetCompareOperator;

[\[dorm.Filters.TdormCriteriaItem-Value\]]{#dorm.Filters.TdormCriteriaItem-Value
label="dorm.Filters.TdormCriteriaItem-Value"}

public property Value: TValue read FValue write SetValue;

[\[dorm.Filters.TdormCriteriaItem-LogicRelation\]]{#dorm.Filters.TdormCriteriaItem-LogicRelation
label="dorm.Filters.TdormCriteriaItem-LogicRelation"}

public property LogicRelation: TdormLogicRelation read FLogicRelation
write SetLogicRelation;

#### **Methods** {#methods-45 .unnumbered}

##### SetAttribute {#setattribute-2 .unnumbered}

[\[dorm.Filters.TdormCriteriaItem-SetAttribute\]]{#dorm.Filters.TdormCriteriaItem-SetAttribute
label="dorm.Filters.TdormCriteriaItem-SetAttribute"}

protected procedure SetAttribute(const Value: string);

##### SetCompareOperator {#setcompareoperator-2 .unnumbered}

[\[dorm.Filters.TdormCriteriaItem-SetCompareOperator\]]{#dorm.Filters.TdormCriteriaItem-SetCompareOperator
label="dorm.Filters.TdormCriteriaItem-SetCompareOperator"}

protected procedure SetCompareOperator(const Value:
TdormCompareOperator);

##### SetValue {#setvalue-2 .unnumbered}

[\[dorm.Filters.TdormCriteriaItem-SetValue\]]{#dorm.Filters.TdormCriteriaItem-SetValue
label="dorm.Filters.TdormCriteriaItem-SetValue"}

protected procedure SetValue(const Value: TValue);

##### SetLogicRelation {#setlogicrelation-2 .unnumbered}

[\[dorm.Filters.TdormCriteriaItem-SetLogicRelation\]]{#dorm.Filters.TdormCriteriaItem-SetLogicRelation
label="dorm.Filters.TdormCriteriaItem-SetLogicRelation"}

protected procedure SetLogicRelation(const Value: TdormLogicRelation);

##### GetLogicRelation {#getlogicrelation-2 .unnumbered}

[\[dorm.Filters.TdormCriteriaItem-GetLogicRelation\]]{#dorm.Filters.TdormCriteriaItem-GetLogicRelation
label="dorm.Filters.TdormCriteriaItem-GetLogicRelation"}

protected function GetLogicRelation: TdormLogicRelation;

##### GetAttribute {#getattribute-2 .unnumbered}

[\[dorm.Filters.TdormCriteriaItem-GetAttribute\]]{#dorm.Filters.TdormCriteriaItem-GetAttribute
label="dorm.Filters.TdormCriteriaItem-GetAttribute"}

protected function GetAttribute: string;

##### GetCompareOperator {#getcompareoperator-2 .unnumbered}

[\[dorm.Filters.TdormCriteriaItem-GetCompareOperator\]]{#dorm.Filters.TdormCriteriaItem-GetCompareOperator
label="dorm.Filters.TdormCriteriaItem-GetCompareOperator"}

protected function GetCompareOperator: TdormCompareOperator;

##### GetValue {#getvalue-2 .unnumbered}

[\[dorm.Filters.TdormCriteriaItem-GetValue\]]{#dorm.Filters.TdormCriteriaItem-GetValue
label="dorm.Filters.TdormCriteriaItem-GetValue"}

protected function GetValue: TValue;

##### Create {#create-16 .unnumbered}

[\[dorm.Filters.TdormCriteriaItem-Create\]]{#dorm.Filters.TdormCriteriaItem-Create
label="dorm.Filters.TdormCriteriaItem-Create"}

public constructor Create(const Attribute: string; CompareOperator:
TdormCompareOperator; Value: TValue); override;

### **TSimpleFinder Class** {#tsimplefinder-class .unnumbered}

### TSimpleFinder Class {#tsimplefinder-class-1 .unnumbered}

[\[dorm.Filters.TSimpleFinder\]]{#dorm.Filters.TSimpleFinder
label="dorm.Filters.TSimpleFinder"}

#### **Hierarchy** {#hierarchy-49 .unnumbered}

TSimpleFinder $>$

TdormCriteria

([\[dorm.Filters.TdormCriteria\]](#dorm.Filters.TdormCriteria){reference-type="ref"
reference="dorm.Filters.TdormCriteria"}) $>$ TInterfacedObject

#### **Fields** {#fields-14 .unnumbered}

[\[dorm.Filters.TSimpleFinder-FSQL\]]{#dorm.Filters.TSimpleFinder-FSQL
label="dorm.Filters.TSimpleFinder-FSQL"}

protected FSQL: string;

[\[dorm.Filters.TSimpleFinder-FItemClassInfo\]]{#dorm.Filters.TSimpleFinder-FItemClassInfo
label="dorm.Filters.TSimpleFinder-FItemClassInfo"}

protected FItemClassInfo: PTypeInfo;

#### **Methods** {#methods-46 .unnumbered}

##### Create {#create-17 .unnumbered}

[\[dorm.Filters.TSimpleFinder-Create\]]{#dorm.Filters.TSimpleFinder-Create
label="dorm.Filters.TSimpleFinder-Create"}

public constructor Create(AItemClassInfo: PTypeInfo; ASQL: string);
virtual;

##### GetSQL {#getsql-2 .unnumbered}

[\[dorm.Filters.TSimpleFinder-GetSQL\]]{#dorm.Filters.TSimpleFinder-GetSQL
label="dorm.Filters.TSimpleFinder-GetSQL"}

public function GetSQL: string;

##### GetItemClassInfo {#getitemclassinfo-1 .unnumbered}

[\[dorm.Filters.TSimpleFinder-GetItemClassInfo\]]{#dorm.Filters.TSimpleFinder-GetItemClassInfo
label="dorm.Filters.TSimpleFinder-GetItemClassInfo"}

public function GetItemClassInfo: PTypeInfo;

Functions and Procedures
------------------------

### **NewCriteria** {#newcriteria-2 .unnumbered}

### NewCriteria {#newcriteria-3 .unnumbered}

[\[dorm.Filters-NewCriteria\]]{#dorm.Filters-NewCriteria
label="dorm.Filters-NewCriteria"}

function NewCriteria(Criteria: ICriteria): ICriteria; overload;

### **NewCriteria** {#newcriteria-4 .unnumbered}

### NewCriteria {#newcriteria-5 .unnumbered}

[\[dorm.Filters-NewCriteria\]]{#dorm.Filters-NewCriteria
label="dorm.Filters-NewCriteria"}

function NewCriteria(const Attribute: string; CompareOperator:
TdormCompareOperator; Value: TValue) : ICriteria; overload;

Types
-----

### **TdormCompareOperator** {#tdormcompareoperator .unnumbered}

### TdormCompareOperator {#tdormcompareoperator-1 .unnumbered}

[\[dorm.Filters-TdormCompareOperator\]]{#dorm.Filters-TdormCompareOperator
label="dorm.Filters-TdormCompareOperator"}

TdormCompareOperator = (\...);

`coEqual`

:   [\[dorm.Filters-coEqual\]]{#dorm.Filters-coEqual
    label="dorm.Filters-coEqual"}

`coGreaterThan`

:   [\[dorm.Filters-coGreaterThan\]]{#dorm.Filters-coGreaterThan
    label="dorm.Filters-coGreaterThan"}

`coLowerThan`

:   [\[dorm.Filters-coLowerThan\]]{#dorm.Filters-coLowerThan
    label="dorm.Filters-coLowerThan"}

`coGreaterOrEqual`

:   [\[dorm.Filters-coGreaterOrEqual\]]{#dorm.Filters-coGreaterOrEqual
    label="dorm.Filters-coGreaterOrEqual"}

`coLowerOrEqual`

:   [\[dorm.Filters-coLowerOrEqual\]]{#dorm.Filters-coLowerOrEqual
    label="dorm.Filters-coLowerOrEqual"}

`coNotEqual`

:   [\[dorm.Filters-coNotEqual\]]{#dorm.Filters-coNotEqual
    label="dorm.Filters-coNotEqual"}

`coLike`

:   [\[dorm.Filters-coLike\]]{#dorm.Filters-coLike
    label="dorm.Filters-coLike"}

`coIsNull`

:   [\[dorm.Filters-coIsNull\]]{#dorm.Filters-coIsNull
    label="dorm.Filters-coIsNull"}

`coIsNotNull`

:   [\[dorm.Filters-coIsNotNull\]]{#dorm.Filters-coIsNotNull
    label="dorm.Filters-coIsNotNull"}

`coIN`

:   [\[dorm.Filters-coIN\]]{#dorm.Filters-coIN
    label="dorm.Filters-coIN"}

### **TdormLogicRelation** {#tdormlogicrelation .unnumbered}

### TdormLogicRelation {#tdormlogicrelation-1 .unnumbered}

[\[dorm.Filters-TdormLogicRelation\]]{#dorm.Filters-TdormLogicRelation
label="dorm.Filters-TdormLogicRelation"}

TdormLogicRelation = (\...);

`lrAnd`

:   [\[dorm.Filters-lrAnd\]]{#dorm.Filters-lrAnd
    label="dorm.Filters-lrAnd"}

`lrOr`

:   [\[dorm.Filters-lrOr\]]{#dorm.Filters-lrOr
    label="dorm.Filters-lrOr"}

Unit dorm.Finders {#dorm.Finders}
=================

Description
-----------

\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*
Copyright 2010-2015 Daniele Teti

Licensed under the Apache License, Version 2.0 (the \"License\"); you
may not use this file except in compliance with the License. You may
obtain a copy of the License at

<http://www.apache.org/licenses/LICENSE-2.0>

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an \"AS IS\" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.
\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*

Overview
--------

\[\\texttt{\\begin{ttfamily}TLimitedQuery\\end{ttfamily} Class}\]

:   

\[\\texttt{\\begin{ttfamily}TLikeFilter\\end{ttfamily} Class}\]

:   

Classes, Interfaces, Objects and Records
----------------------------------------

### **TLimitedQuery Class abstract** {#tlimitedquery-class-abstract .unnumbered}

### TLimitedQuery Class abstract {#tlimitedquery-class-abstract-1 .unnumbered}

[\[dorm.Finders.TLimitedQuery\]]{#dorm.Finders.TLimitedQuery
label="dorm.Finders.TLimitedQuery"}

#### **Hierarchy** {#hierarchy-50 .unnumbered}

TLimitedQuery $>$

TdormCriteria

([\[dorm.Filters.TdormCriteria\]](#dorm.Filters.TdormCriteria){reference-type="ref"
reference="dorm.Filters.TdormCriteria"}) $>$ TInterfacedObject

#### **Properties** {#properties-6 .unnumbered}

[\[dorm.Finders.TLimitedQuery-MaxRows\]]{#dorm.Finders.TLimitedQuery-MaxRows
label="dorm.Finders.TLimitedQuery-MaxRows"}

public property MaxRows: Integer read FMaxRows write SetMaxRows;

#### **Methods** {#methods-47 .unnumbered}

##### Create {#create-18 .unnumbered}

[\[dorm.Finders.TLimitedQuery-Create\]]{#dorm.Finders.TLimitedQuery-Create
label="dorm.Finders.TLimitedQuery-Create"}

public constructor Create; override;

##### GetSQL {#getsql-3 .unnumbered}

[\[dorm.Finders.TLimitedQuery-GetSQL\]]{#dorm.Finders.TLimitedQuery-GetSQL
label="dorm.Finders.TLimitedQuery-GetSQL"}

public function GetSQL: string; virtual; abstract;

##### GetItemClassInfo {#getitemclassinfo-2 .unnumbered}

[\[dorm.Finders.TLimitedQuery-GetItemClassInfo\]]{#dorm.Finders.TLimitedQuery-GetItemClassInfo
label="dorm.Finders.TLimitedQuery-GetItemClassInfo"}

public function GetItemClassInfo: PTypeInfo; virtual; abstract;

### **TLikeFilter Class** {#tlikefilter-class .unnumbered}

### TLikeFilter Class {#tlikefilter-class-1 .unnumbered}

[\[dorm.Finders.TLikeFilter\]]{#dorm.Finders.TLikeFilter
label="dorm.Finders.TLikeFilter"}

#### **Hierarchy** {#hierarchy-51 .unnumbered}

TLikeFilter $>$

TdormCriteria

([\[dorm.Filters.TdormCriteria\]](#dorm.Filters.TdormCriteria){reference-type="ref"
reference="dorm.Filters.TdormCriteria"}) $>$ TInterfacedObject

#### **Properties** {#properties-7 .unnumbered}

[\[dorm.Finders.TLikeFilter-FieldName\]]{#dorm.Finders.TLikeFilter-FieldName
label="dorm.Finders.TLikeFilter-FieldName"}

public property FieldName: string read FFieldName write FFieldName;

[\[dorm.Finders.TLikeFilter-Value\]]{#dorm.Finders.TLikeFilter-Value
label="dorm.Finders.TLikeFilter-Value"}

public property Value: string read FValue write FValue;

#### **Methods** {#methods-48 .unnumbered}

##### GetSQL {#getsql-4 .unnumbered}

[\[dorm.Finders.TLikeFilter-GetSQL\]]{#dorm.Finders.TLikeFilter-GetSQL
label="dorm.Finders.TLikeFilter-GetSQL"}

public function GetSQL: string; virtual; abstract;

##### GetItemClassInfo {#getitemclassinfo-3 .unnumbered}

[\[dorm.Finders.TLikeFilter-GetItemClassInfo\]]{#dorm.Finders.TLikeFilter-GetItemClassInfo
label="dorm.Finders.TLikeFilter-GetItemClassInfo"}

public function GetItemClassInfo: PTypeInfo; virtual; abstract;

Unit dorm.loggers {#dorm.loggers}
=================

Unit dorm.loggers.CodeSite {#dorm.loggers.CodeSite}
==========================

Description
-----------

\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*
Copyright 2010-2016 Daniele Teti

Licensed under the Apache License, Version 2.0 (the \"License\"); you
may not use this file except in compliance with the License. You may
obtain a copy of the License at

<http://www.apache.org/licenses/LICENSE-2.0>

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an \"AS IS\" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.
\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*

Overview
--------

\[\\texttt{\\begin{ttfamily}TdormCodeSiteBaseLog\\end{ttfamily} Class}\]

:   

\[\\texttt{\\begin{ttfamily}TCodeSiteFileLog\\end{ttfamily} Class}\]

:   

\[\\texttt{\\begin{ttfamily}TCodeSiteLiveLog\\end{ttfamily} Class}\]

:   

\[\\texttt{\\begin{ttfamily}TCodeSiteDefaultLog\\end{ttfamily} Class}\]

:   

\[\\texttt{\\begin{ttfamily}TCodeSiteWarningErrorLog\\end{ttfamily} Class}\]

:   

Classes, Interfaces, Objects and Records
----------------------------------------

### **TdormCodeSiteBaseLog Class abstract** {#tdormcodesitebaselog-class-abstract .unnumbered}

### TdormCodeSiteBaseLog Class abstract {#tdormcodesitebaselog-class-abstract-1 .unnumbered}

[\[dorm.loggers.CodeSite.TdormCodeSiteBaseLog\]]{#dorm.loggers.CodeSite.TdormCodeSiteBaseLog
label="dorm.loggers.CodeSite.TdormCodeSiteBaseLog"}

#### **Hierarchy** {#hierarchy-52 .unnumbered}

TdormCodeSiteBaseLog $>$

TdormInterfacedObject

([\[dorm.Commons.TdormInterfacedObject\]](#dorm.Commons.TdormInterfacedObject){reference-type="ref"
reference="dorm.Commons.TdormInterfacedObject"}) $>$ TInterfacedObject

#### **Fields** {#fields-15 .unnumbered}

[\[dorm.loggers.CodeSite.TdormCodeSiteBaseLog-dest\]]{#dorm.loggers.CodeSite.TdormCodeSiteBaseLog-dest
label="dorm.loggers.CodeSite.TdormCodeSiteBaseLog-dest"}

protected dest: TCodeSiteDestination;

#### **Methods** {#methods-49 .unnumbered}

##### register {#register-13 .unnumbered}

[\[dorm.loggers.CodeSite.TdormCodeSiteBaseLog-register\]]{#dorm.loggers.CodeSite.TdormCodeSiteBaseLog-register
label="dorm.loggers.CodeSite.TdormCodeSiteBaseLog-register"}

public class procedure register;

##### Destroy {#destroy-15 .unnumbered}

[\[dorm.loggers.CodeSite.TdormCodeSiteBaseLog-Destroy\]]{#dorm.loggers.CodeSite.TdormCodeSiteBaseLog-Destroy
label="dorm.loggers.CodeSite.TdormCodeSiteBaseLog-Destroy"}

public destructor Destroy; override;

##### EnterLevel {#enterlevel-1 .unnumbered}

[\[dorm.loggers.CodeSite.TdormCodeSiteBaseLog-EnterLevel\]]{#dorm.loggers.CodeSite.TdormCodeSiteBaseLog-EnterLevel
label="dorm.loggers.CodeSite.TdormCodeSiteBaseLog-EnterLevel"}

public procedure EnterLevel(const Value: string);

##### ExitLevel {#exitlevel-1 .unnumbered}

[\[dorm.loggers.CodeSite.TdormCodeSiteBaseLog-ExitLevel\]]{#dorm.loggers.CodeSite.TdormCodeSiteBaseLog-ExitLevel
label="dorm.loggers.CodeSite.TdormCodeSiteBaseLog-ExitLevel"}

public procedure ExitLevel(const Value: string);

##### Error {#error-1 .unnumbered}

[\[dorm.loggers.CodeSite.TdormCodeSiteBaseLog-Error\]]{#dorm.loggers.CodeSite.TdormCodeSiteBaseLog-Error
label="dorm.loggers.CodeSite.TdormCodeSiteBaseLog-Error"}

public procedure Error(const Value: string);

##### Warning {#warning-1 .unnumbered}

[\[dorm.loggers.CodeSite.TdormCodeSiteBaseLog-Warning\]]{#dorm.loggers.CodeSite.TdormCodeSiteBaseLog-Warning
label="dorm.loggers.CodeSite.TdormCodeSiteBaseLog-Warning"}

public procedure Warning(const Value: string);

##### Info {#info-1 .unnumbered}

[\[dorm.loggers.CodeSite.TdormCodeSiteBaseLog-Info\]]{#dorm.loggers.CodeSite.TdormCodeSiteBaseLog-Info
label="dorm.loggers.CodeSite.TdormCodeSiteBaseLog-Info"}

public procedure Info(const Value: string);

##### Debug {#debug-1 .unnumbered}

[\[dorm.loggers.CodeSite.TdormCodeSiteBaseLog-Debug\]]{#dorm.loggers.CodeSite.TdormCodeSiteBaseLog-Debug
label="dorm.loggers.CodeSite.TdormCodeSiteBaseLog-Debug"}

public procedure Debug(const Value: string);

##### AfterConstruction {#afterconstruction .unnumbered}

[\[dorm.loggers.CodeSite.TdormCodeSiteBaseLog-AfterConstruction\]]{#dorm.loggers.CodeSite.TdormCodeSiteBaseLog-AfterConstruction
label="dorm.loggers.CodeSite.TdormCodeSiteBaseLog-AfterConstruction"}

public procedure AfterConstruction; override;

### **TCodeSiteFileLog Class** {#tcodesitefilelog-class .unnumbered}

### TCodeSiteFileLog Class {#tcodesitefilelog-class-1 .unnumbered}

[\[dorm.loggers.CodeSite.TCodeSiteFileLog\]]{#dorm.loggers.CodeSite.TCodeSiteFileLog
label="dorm.loggers.CodeSite.TCodeSiteFileLog"}

#### **Hierarchy** {#hierarchy-53 .unnumbered}

TCodeSiteFileLog $>$

TdormCodeSiteBaseLog

([\[dorm.loggers.CodeSite.TdormCodeSiteBaseLog\]](#dorm.loggers.CodeSite.TdormCodeSiteBaseLog){reference-type="ref"
reference="dorm.loggers.CodeSite.TdormCodeSiteBaseLog"}) $>$

TdormInterfacedObject

([\[dorm.Commons.TdormInterfacedObject\]](#dorm.Commons.TdormInterfacedObject){reference-type="ref"
reference="dorm.Commons.TdormInterfacedObject"}) $>$ TInterfacedObject

#### **Methods** {#methods-50 .unnumbered}

##### AfterConstruction {#afterconstruction-1 .unnumbered}

[\[dorm.loggers.CodeSite.TCodeSiteFileLog-AfterConstruction\]]{#dorm.loggers.CodeSite.TCodeSiteFileLog-AfterConstruction
label="dorm.loggers.CodeSite.TCodeSiteFileLog-AfterConstruction"}

public procedure AfterConstruction; override;

### **TCodeSiteLiveLog Class** {#tcodesitelivelog-class .unnumbered}

### TCodeSiteLiveLog Class {#tcodesitelivelog-class-1 .unnumbered}

[\[dorm.loggers.CodeSite.TCodeSiteLiveLog\]]{#dorm.loggers.CodeSite.TCodeSiteLiveLog
label="dorm.loggers.CodeSite.TCodeSiteLiveLog"}

#### **Hierarchy** {#hierarchy-54 .unnumbered}

TCodeSiteLiveLog $>$

TdormCodeSiteBaseLog

([\[dorm.loggers.CodeSite.TdormCodeSiteBaseLog\]](#dorm.loggers.CodeSite.TdormCodeSiteBaseLog){reference-type="ref"
reference="dorm.loggers.CodeSite.TdormCodeSiteBaseLog"}) $>$

TdormInterfacedObject

([\[dorm.Commons.TdormInterfacedObject\]](#dorm.Commons.TdormInterfacedObject){reference-type="ref"
reference="dorm.Commons.TdormInterfacedObject"}) $>$ TInterfacedObject

#### **Methods** {#methods-51 .unnumbered}

##### AfterConstruction {#afterconstruction-2 .unnumbered}

[\[dorm.loggers.CodeSite.TCodeSiteLiveLog-AfterConstruction\]]{#dorm.loggers.CodeSite.TCodeSiteLiveLog-AfterConstruction
label="dorm.loggers.CodeSite.TCodeSiteLiveLog-AfterConstruction"}

public procedure AfterConstruction; override;

### **TCodeSiteDefaultLog Class** {#tcodesitedefaultlog-class .unnumbered}

### TCodeSiteDefaultLog Class {#tcodesitedefaultlog-class-1 .unnumbered}

[\[dorm.loggers.CodeSite.TCodeSiteDefaultLog\]]{#dorm.loggers.CodeSite.TCodeSiteDefaultLog
label="dorm.loggers.CodeSite.TCodeSiteDefaultLog"}

#### **Hierarchy** {#hierarchy-55 .unnumbered}

TCodeSiteDefaultLog $>$

TdormCodeSiteBaseLog

([\[dorm.loggers.CodeSite.TdormCodeSiteBaseLog\]](#dorm.loggers.CodeSite.TdormCodeSiteBaseLog){reference-type="ref"
reference="dorm.loggers.CodeSite.TdormCodeSiteBaseLog"}) $>$

TdormInterfacedObject

([\[dorm.Commons.TdormInterfacedObject\]](#dorm.Commons.TdormInterfacedObject){reference-type="ref"
reference="dorm.Commons.TdormInterfacedObject"}) $>$ TInterfacedObject

### **TCodeSiteWarningErrorLog Class** {#tcodesitewarningerrorlog-class .unnumbered}

### TCodeSiteWarningErrorLog Class {#tcodesitewarningerrorlog-class-1 .unnumbered}

[\[dorm.loggers.CodeSite.TCodeSiteWarningErrorLog\]]{#dorm.loggers.CodeSite.TCodeSiteWarningErrorLog
label="dorm.loggers.CodeSite.TCodeSiteWarningErrorLog"}

#### **Hierarchy** {#hierarchy-56 .unnumbered}

TCodeSiteWarningErrorLog $>$

TCodeSiteDefaultLog

([\[dorm.loggers.CodeSite.TCodeSiteDefaultLog\]](#dorm.loggers.CodeSite.TCodeSiteDefaultLog){reference-type="ref"
reference="dorm.loggers.CodeSite.TCodeSiteDefaultLog"}) $>$

TdormCodeSiteBaseLog

([\[dorm.loggers.CodeSite.TdormCodeSiteBaseLog\]](#dorm.loggers.CodeSite.TdormCodeSiteBaseLog){reference-type="ref"
reference="dorm.loggers.CodeSite.TdormCodeSiteBaseLog"}) $>$

TdormInterfacedObject

([\[dorm.Commons.TdormInterfacedObject\]](#dorm.Commons.TdormInterfacedObject){reference-type="ref"
reference="dorm.Commons.TdormInterfacedObject"}) $>$ TInterfacedObject

#### **Methods** {#methods-52 .unnumbered}

##### EnterLevel {#enterlevel-2 .unnumbered}

[\[dorm.loggers.CodeSite.TCodeSiteWarningErrorLog-EnterLevel\]]{#dorm.loggers.CodeSite.TCodeSiteWarningErrorLog-EnterLevel
label="dorm.loggers.CodeSite.TCodeSiteWarningErrorLog-EnterLevel"}

public procedure EnterLevel(const Value: string);

##### ExitLevel {#exitlevel-2 .unnumbered}

[\[dorm.loggers.CodeSite.TCodeSiteWarningErrorLog-ExitLevel\]]{#dorm.loggers.CodeSite.TCodeSiteWarningErrorLog-ExitLevel
label="dorm.loggers.CodeSite.TCodeSiteWarningErrorLog-ExitLevel"}

public procedure ExitLevel(const Value: string);

##### Error {#error-2 .unnumbered}

[\[dorm.loggers.CodeSite.TCodeSiteWarningErrorLog-Error\]]{#dorm.loggers.CodeSite.TCodeSiteWarningErrorLog-Error
label="dorm.loggers.CodeSite.TCodeSiteWarningErrorLog-Error"}

public procedure Error(const Value: string);

##### Warning {#warning-2 .unnumbered}

[\[dorm.loggers.CodeSite.TCodeSiteWarningErrorLog-Warning\]]{#dorm.loggers.CodeSite.TCodeSiteWarningErrorLog-Warning
label="dorm.loggers.CodeSite.TCodeSiteWarningErrorLog-Warning"}

public procedure Warning(const Value: string);

##### Info {#info-2 .unnumbered}

[\[dorm.loggers.CodeSite.TCodeSiteWarningErrorLog-Info\]]{#dorm.loggers.CodeSite.TCodeSiteWarningErrorLog-Info
label="dorm.loggers.CodeSite.TCodeSiteWarningErrorLog-Info"}

public procedure Info(const Value: string);

##### Debug {#debug-2 .unnumbered}

[\[dorm.loggers.CodeSite.TCodeSiteWarningErrorLog-Debug\]]{#dorm.loggers.CodeSite.TCodeSiteWarningErrorLog-Debug
label="dorm.loggers.CodeSite.TCodeSiteWarningErrorLog-Debug"}

public procedure Debug(const Value: string);

##### AfterConstruction {#afterconstruction-3 .unnumbered}

[\[dorm.loggers.CodeSite.TCodeSiteWarningErrorLog-AfterConstruction\]]{#dorm.loggers.CodeSite.TCodeSiteWarningErrorLog-AfterConstruction
label="dorm.loggers.CodeSite.TCodeSiteWarningErrorLog-AfterConstruction"}

public procedure AfterConstruction; override;

Unit dorm.loggers.FileLog {#dorm.loggers.FileLog}
=========================

Description
-----------

\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*
Copyright 2010-2015 Daniele Teti

Licensed under the Apache License, Version 2.0 (the \"License\"); you
may not use this file except in compliance with the License. You may
obtain a copy of the License at

<http://www.apache.org/licenses/LICENSE-2.0>

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an \"AS IS\" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.
\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*

Overview
--------

\[\\texttt{\\begin{ttfamily}TdormFileLog\\end{ttfamily} Class}\]

:   

Classes, Interfaces, Objects and Records
----------------------------------------

### **TdormFileLog Class** {#tdormfilelog-class .unnumbered}

### TdormFileLog Class {#tdormfilelog-class-1 .unnumbered}

[\[dorm.loggers.FileLog.TdormFileLog\]]{#dorm.loggers.FileLog.TdormFileLog
label="dorm.loggers.FileLog.TdormFileLog"}

#### **Hierarchy** {#hierarchy-57 .unnumbered}

TdormFileLog $>$

TdormInterfacedObject

([\[dorm.Commons.TdormInterfacedObject\]](#dorm.Commons.TdormInterfacedObject){reference-type="ref"
reference="dorm.Commons.TdormInterfacedObject"}) $>$ TInterfacedObject

#### **Fields** {#fields-16 .unnumbered}

[\[dorm.loggers.FileLog.TdormFileLog-FIndent\]]{#dorm.loggers.FileLog.TdormFileLog-FIndent
label="dorm.loggers.FileLog.TdormFileLog-FIndent"}

protected FIndent: Integer;

[\[dorm.loggers.FileLog.TdormFileLog-FFile\]]{#dorm.loggers.FileLog.TdormFileLog-FFile
label="dorm.loggers.FileLog.TdormFileLog-FFile"}

protected FFile: TStreamWriter;

[\[dorm.loggers.FileLog.TdormFileLog-INDENT\_WIDTH\]]{#dorm.loggers.FileLog.TdormFileLog-INDENT_WIDTH
label="dorm.loggers.FileLog.TdormFileLog-INDENT_WIDTH"}

protected const INDENT\_WIDTH = 2;

#### **Methods** {#methods-53 .unnumbered}

##### IndentToStr {#indenttostr .unnumbered}

[\[dorm.loggers.FileLog.TdormFileLog-IndentToStr\]]{#dorm.loggers.FileLog.TdormFileLog-IndentToStr
label="dorm.loggers.FileLog.TdormFileLog-IndentToStr"}

protected function IndentToStr: String;

##### GetTimeStamp {#gettimestamp .unnumbered}

[\[dorm.loggers.FileLog.TdormFileLog-GetTimeStamp\]]{#dorm.loggers.FileLog.TdormFileLog-GetTimeStamp
label="dorm.loggers.FileLog.TdormFileLog-GetTimeStamp"}

protected function GetTimeStamp: string;

##### Log {#log .unnumbered}

[\[dorm.loggers.FileLog.TdormFileLog-Log\]]{#dorm.loggers.FileLog.TdormFileLog-Log
label="dorm.loggers.FileLog.TdormFileLog-Log"}

protected procedure Log(const Value: string);

##### Init {#init .unnumbered}

[\[dorm.loggers.FileLog.TdormFileLog-Init\]]{#dorm.loggers.FileLog.TdormFileLog-Init
label="dorm.loggers.FileLog.TdormFileLog-Init"}

protected procedure Init;

##### IncIndent {#incindent .unnumbered}

[\[dorm.loggers.FileLog.TdormFileLog-IncIndent\]]{#dorm.loggers.FileLog.TdormFileLog-IncIndent
label="dorm.loggers.FileLog.TdormFileLog-IncIndent"}

protected procedure IncIndent;

##### DecIndent {#decindent .unnumbered}

[\[dorm.loggers.FileLog.TdormFileLog-DecIndent\]]{#dorm.loggers.FileLog.TdormFileLog-DecIndent
label="dorm.loggers.FileLog.TdormFileLog-DecIndent"}

protected procedure DecIndent;

##### register {#register-14 .unnumbered}

[\[dorm.loggers.FileLog.TdormFileLog-register\]]{#dorm.loggers.FileLog.TdormFileLog-register
label="dorm.loggers.FileLog.TdormFileLog-register"}

public class procedure register;

##### Destroy {#destroy-16 .unnumbered}

[\[dorm.loggers.FileLog.TdormFileLog-Destroy\]]{#dorm.loggers.FileLog.TdormFileLog-Destroy
label="dorm.loggers.FileLog.TdormFileLog-Destroy"}

public destructor Destroy; override;

##### Error {#error-3 .unnumbered}

[\[dorm.loggers.FileLog.TdormFileLog-Error\]]{#dorm.loggers.FileLog.TdormFileLog-Error
label="dorm.loggers.FileLog.TdormFileLog-Error"}

public procedure Error(const Value: string);

##### Warning {#warning-3 .unnumbered}

[\[dorm.loggers.FileLog.TdormFileLog-Warning\]]{#dorm.loggers.FileLog.TdormFileLog-Warning
label="dorm.loggers.FileLog.TdormFileLog-Warning"}

public procedure Warning(const Value: string);

##### Info {#info-3 .unnumbered}

[\[dorm.loggers.FileLog.TdormFileLog-Info\]]{#dorm.loggers.FileLog.TdormFileLog-Info
label="dorm.loggers.FileLog.TdormFileLog-Info"}

public procedure Info(const Value: string);

##### Debug {#debug-3 .unnumbered}

[\[dorm.loggers.FileLog.TdormFileLog-Debug\]]{#dorm.loggers.FileLog.TdormFileLog-Debug
label="dorm.loggers.FileLog.TdormFileLog-Debug"}

public procedure Debug(const Value: string);

##### AfterConstruction {#afterconstruction-4 .unnumbered}

[\[dorm.loggers.FileLog.TdormFileLog-AfterConstruction\]]{#dorm.loggers.FileLog.TdormFileLog-AfterConstruction
label="dorm.loggers.FileLog.TdormFileLog-AfterConstruction"}

public procedure AfterConstruction; override;

##### EnterLevel {#enterlevel-3 .unnumbered}

[\[dorm.loggers.FileLog.TdormFileLog-EnterLevel\]]{#dorm.loggers.FileLog.TdormFileLog-EnterLevel
label="dorm.loggers.FileLog.TdormFileLog-EnterLevel"}

public procedure EnterLevel(const Value: string);

##### ExitLevel {#exitlevel-3 .unnumbered}

[\[dorm.loggers.FileLog.TdormFileLog-ExitLevel\]]{#dorm.loggers.FileLog.TdormFileLog-ExitLevel
label="dorm.loggers.FileLog.TdormFileLog-ExitLevel"}

public procedure ExitLevel(const Value: string);

Unit dorm.loggers.SmartInspect {#dorm.loggers.SmartInspect}
==============================

Description
-----------

\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*
Copyright 2010-2016 Daniele Teti

Licensed under the Apache License, Version 2.0 (the \"License\"); you
may not use this file except in compliance with the License. You may
obtain a copy of the License at

<http://www.apache.org/licenses/LICENSE-2.0>

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an \"AS IS\" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.
\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*

Overview
--------

\[\\texttt{\\begin{ttfamily}TdormSILog\\end{ttfamily} Class}\]

:   

Classes, Interfaces, Objects and Records
----------------------------------------

### **TdormSILog Class abstract** {#tdormsilog-class-abstract .unnumbered}

### TdormSILog Class abstract {#tdormsilog-class-abstract-1 .unnumbered}

[\[dorm.loggers.SmartInspect.TdormSILog\]]{#dorm.loggers.SmartInspect.TdormSILog
label="dorm.loggers.SmartInspect.TdormSILog"}

#### **Hierarchy** {#hierarchy-58 .unnumbered}

TdormSILog $>$

TdormInterfacedObject

([\[dorm.Commons.TdormInterfacedObject\]](#dorm.Commons.TdormInterfacedObject){reference-type="ref"
reference="dorm.Commons.TdormInterfacedObject"}) $>$ TInterfacedObject

#### **Fields** {#fields-17 .unnumbered}

[\[dorm.loggers.SmartInspect.TdormSILog-session\]]{#dorm.loggers.SmartInspect.TdormSILog-session
label="dorm.loggers.SmartInspect.TdormSILog-session"}

protected session: TSiSession;

#### **Methods** {#methods-54 .unnumbered}

##### register {#register-15 .unnumbered}

[\[dorm.loggers.SmartInspect.TdormSILog-register\]]{#dorm.loggers.SmartInspect.TdormSILog-register
label="dorm.loggers.SmartInspect.TdormSILog-register"}

public class procedure register;

##### Destroy {#destroy-17 .unnumbered}

[\[dorm.loggers.SmartInspect.TdormSILog-Destroy\]]{#dorm.loggers.SmartInspect.TdormSILog-Destroy
label="dorm.loggers.SmartInspect.TdormSILog-Destroy"}

public destructor Destroy; override;

##### EnterLevel {#enterlevel-4 .unnumbered}

[\[dorm.loggers.SmartInspect.TdormSILog-EnterLevel\]]{#dorm.loggers.SmartInspect.TdormSILog-EnterLevel
label="dorm.loggers.SmartInspect.TdormSILog-EnterLevel"}

public procedure EnterLevel(const Value: string);

##### ExitLevel {#exitlevel-4 .unnumbered}

[\[dorm.loggers.SmartInspect.TdormSILog-ExitLevel\]]{#dorm.loggers.SmartInspect.TdormSILog-ExitLevel
label="dorm.loggers.SmartInspect.TdormSILog-ExitLevel"}

public procedure ExitLevel(const Value: string);

##### Error {#error-4 .unnumbered}

[\[dorm.loggers.SmartInspect.TdormSILog-Error\]]{#dorm.loggers.SmartInspect.TdormSILog-Error
label="dorm.loggers.SmartInspect.TdormSILog-Error"}

public procedure Error(const Value: string);

##### Warning {#warning-4 .unnumbered}

[\[dorm.loggers.SmartInspect.TdormSILog-Warning\]]{#dorm.loggers.SmartInspect.TdormSILog-Warning
label="dorm.loggers.SmartInspect.TdormSILog-Warning"}

public procedure Warning(const Value: string);

##### Info {#info-4 .unnumbered}

[\[dorm.loggers.SmartInspect.TdormSILog-Info\]]{#dorm.loggers.SmartInspect.TdormSILog-Info
label="dorm.loggers.SmartInspect.TdormSILog-Info"}

public procedure Info(const Value: string);

##### Debug {#debug-4 .unnumbered}

[\[dorm.loggers.SmartInspect.TdormSILog-Debug\]]{#dorm.loggers.SmartInspect.TdormSILog-Debug
label="dorm.loggers.SmartInspect.TdormSILog-Debug"}

public procedure Debug(const Value: string);

##### AfterConstruction {#afterconstruction-5 .unnumbered}

[\[dorm.loggers.SmartInspect.TdormSILog-AfterConstruction\]]{#dorm.loggers.SmartInspect.TdormSILog-AfterConstruction
label="dorm.loggers.SmartInspect.TdormSILog-AfterConstruction"}

public procedure AfterConstruction; override;

Constants
---------

### **SISessionName** {#sisessionname .unnumbered}

### SISessionName {#sisessionname-1 .unnumbered}

[\[dorm.loggers.SmartInspect-SISessionName\]]{#dorm.loggers.SmartInspect-SISessionName
label="dorm.loggers.SmartInspect-SISessionName"}

SISessionName = 'dorm';

Unit dorm.Mappings {#dorm.Mappings}
==================

Overview
--------

\[\\texttt{\\begin{ttfamily}Entity\\end{ttfamily} Class}\]

:   

\[\\texttt{\\begin{ttfamily}Column\\end{ttfamily} Class}\]

:   

\[\\texttt{\\begin{ttfamily}NoAutomapping\\end{ttfamily} Class}\]

:   

\[\\texttt{\\begin{ttfamily}Nullable\\end{ttfamily} Class}\]

:   

\[\\texttt{\\begin{ttfamily}Size\\end{ttfamily} Class}\]

:   

\[\\texttt{\\begin{ttfamily}DefaultValue\\end{ttfamily} Class}\]

:   

\[\\texttt{\\begin{ttfamily}ListOf\\end{ttfamily} Class}\]

:   

\[\\texttt{\\begin{ttfamily}TCustomRelationAttribute\\end{ttfamily} Class}\]

:   

\[\\texttt{\\begin{ttfamily}Lazy\\end{ttfamily} Class}\]

:   

\[\\texttt{\\begin{ttfamily}HasOne\\end{ttfamily} Class}\]

:   

\[\\texttt{\\begin{ttfamily}HasMany\\end{ttfamily} Class}\]

:   

\[\\texttt{\\begin{ttfamily}BelongsTo\\end{ttfamily} Class}\]

:   

\[\\texttt{\\begin{ttfamily}Id\\end{ttfamily} Class}\]

:   

\[\\texttt{\\begin{ttfamily}Transient\\end{ttfamily} Class}\]

:   

\[\\texttt{\\begin{ttfamily}TMappingCache\\end{ttfamily} Record}\]

:   

\[\\texttt{\\begin{ttfamily}TMappingField\\end{ttfamily} Class}\]

:   

\[\\texttt{\\begin{ttfamily}TMappingRelation\\end{ttfamily} Class}\]

:   

\[\\texttt{\\begin{ttfamily}TMappingBelongsTo\\end{ttfamily} Class}\]

:   

\[\\texttt{\\begin{ttfamily}TMappingFieldList\\end{ttfamily} Class}\]

:   

\[\\texttt{\\begin{ttfamily}TMappingRelationList\\end{ttfamily} Class}\]

:   

\[\\texttt{\\begin{ttfamily}TMappingBelongsToList\\end{ttfamily} Class}\]

:   

\[\\texttt{\\begin{ttfamily}TMappingTable\\end{ttfamily} Class}\]

:   

Classes, Interfaces, Objects and Records
----------------------------------------

### **Entity Class** {#entity-class .unnumbered}

### Entity Class {#entity-class-1 .unnumbered}

[\[dorm.Mappings.Entity\]]{#dorm.Mappings.Entity
label="dorm.Mappings.Entity"}

#### **Hierarchy** {#hierarchy-59 .unnumbered}

Entity $>$ TCustomAttribute

#### **Description** {#description-16 .unnumbered}

Mapping Attibutes

#### **Properties** {#properties-8 .unnumbered}

[\[dorm.Mappings.Entity-TableName\]]{#dorm.Mappings.Entity-TableName
label="dorm.Mappings.Entity-TableName"}

public property TableName: string read FTableName;

[\[dorm.Mappings.Entity-package\]]{#dorm.Mappings.Entity-package
label="dorm.Mappings.Entity-package"}

public property package: string read FPackage;

#### **Methods** {#methods-55 .unnumbered}

##### Create {#create-19 .unnumbered}

[\[dorm.Mappings.Entity-Create\]]{#dorm.Mappings.Entity-Create
label="dorm.Mappings.Entity-Create"}

public constructor Create(const ATableName: string = "; const
APackageName: string = ");

### **Column Class** {#column-class .unnumbered}

### Column Class {#column-class-1 .unnumbered}

[\[dorm.Mappings.Column\]]{#dorm.Mappings.Column
label="dorm.Mappings.Column"}

#### **Hierarchy** {#hierarchy-60 .unnumbered}

Column $>$ TCustomAttribute

#### **Properties** {#properties-9 .unnumbered}

[\[dorm.Mappings.Column-FieldName\]]{#dorm.Mappings.Column-FieldName
label="dorm.Mappings.Column-FieldName"}

public property FieldName: string read FFieldName write FFieldName;

[\[dorm.Mappings.Column-FieldType\]]{#dorm.Mappings.Column-FieldType
label="dorm.Mappings.Column-FieldType"}

public property FieldType: string read FFieldType write FFieldType;

[\[dorm.Mappings.Column-Size\]]{#dorm.Mappings.Column-Size
label="dorm.Mappings.Column-Size"}

public property Size: Cardinal read FSize write FSize;

[\[dorm.Mappings.Column-Precision\]]{#dorm.Mappings.Column-Precision
label="dorm.Mappings.Column-Precision"}

public property Precision: Cardinal read FPrecision write FPrecision;

[\[dorm.Mappings.Column-DefaultValue\]]{#dorm.Mappings.Column-DefaultValue
label="dorm.Mappings.Column-DefaultValue"}

public property DefaultValue: string read FDefaultValue write
FDefaultValue;

#### **Methods** {#methods-56 .unnumbered}

##### Create {#create-20 .unnumbered}

[\[dorm.Mappings.Column-Create\]]{#dorm.Mappings.Column-Create
label="dorm.Mappings.Column-Create"}

public constructor Create; overload;

##### Create {#create-21 .unnumbered}

[\[dorm.Mappings.Column-Create\]]{#dorm.Mappings.Column-Create
label="dorm.Mappings.Column-Create"}

public constructor Create(const AColumnName: string; ASize: Cardinal =
0; APrecision: Cardinal = 0; ADefaultValue: string = "); overload;

##### Create {#create-22 .unnumbered}

[\[dorm.Mappings.Column-Create\]]{#dorm.Mappings.Column-Create
label="dorm.Mappings.Column-Create"}

public constructor Create(const AColumnName: string; AFieldType: string;
ASize: Cardinal = 0; APrecision: Cardinal = 0; ADefaultValue: string =
"); overload;

### **NoAutomapping Class** {#noautomapping-class .unnumbered}

### NoAutomapping Class {#noautomapping-class-1 .unnumbered}

[\[dorm.Mappings.NoAutomapping\]]{#dorm.Mappings.NoAutomapping
label="dorm.Mappings.NoAutomapping"}

#### **Hierarchy** {#hierarchy-61 .unnumbered}

NoAutomapping $>$ TCustomAttribute

### **Nullable Class** {#nullable-class .unnumbered}

### Nullable Class {#nullable-class-1 .unnumbered}

[\[dorm.Mappings.Nullable\]]{#dorm.Mappings.Nullable
label="dorm.Mappings.Nullable"}

#### **Hierarchy** {#hierarchy-62 .unnumbered}

Nullable $>$ TCustomAttribute

#### **Description** {#description-17 .unnumbered}

if this attribute is present and the value type is integer, float, date,
datetime or time, and the value is 0, then in the database is inserted a
null instead of 0

### **Size Class** {#size-class .unnumbered}

### Size Class {#size-class-1 .unnumbered}

[\[dorm.Mappings.Size\]]{#dorm.Mappings.Size label="dorm.Mappings.Size"}

#### **Hierarchy** {#hierarchy-63 .unnumbered}

Size $>$ TCustomAttribute

#### **Properties** {#properties-10 .unnumbered}

[\[dorm.Mappings.Size-ColumnSize\]]{#dorm.Mappings.Size-ColumnSize
label="dorm.Mappings.Size-ColumnSize"}

public property ColumnSize: Cardinal read FColumnSize;

[\[dorm.Mappings.Size-ColumnPrecision\]]{#dorm.Mappings.Size-ColumnPrecision
label="dorm.Mappings.Size-ColumnPrecision"}

public property ColumnPrecision: Cardinal read FColumnPrecision;

#### **Methods** {#methods-57 .unnumbered}

##### Create {#create-23 .unnumbered}

[\[dorm.Mappings.Size-Create\]]{#dorm.Mappings.Size-Create
label="dorm.Mappings.Size-Create"}

public constructor Create(const ASize: Cardinal; const APrecision:
Cardinal = 0);

### **DefaultValue Class** {#defaultvalue-class .unnumbered}

### DefaultValue Class {#defaultvalue-class-1 .unnumbered}

[\[dorm.Mappings.DefaultValue\]]{#dorm.Mappings.DefaultValue
label="dorm.Mappings.DefaultValue"}

#### **Hierarchy** {#hierarchy-64 .unnumbered}

DefaultValue $>$ TCustomAttribute

#### **Properties** {#properties-11 .unnumbered}

[\[dorm.Mappings.DefaultValue-Value\]]{#dorm.Mappings.DefaultValue-Value
label="dorm.Mappings.DefaultValue-Value"}

public property Value: string read FValue;

#### **Methods** {#methods-58 .unnumbered}

##### Create {#create-24 .unnumbered}

[\[dorm.Mappings.DefaultValue-Create\]]{#dorm.Mappings.DefaultValue-Create
label="dorm.Mappings.DefaultValue-Create"}

public constructor Create(const ADefaultValue: string);

### **ListOf Class** {#listof-class .unnumbered}

### ListOf Class {#listof-class-1 .unnumbered}

[\[dorm.Mappings.ListOf\]]{#dorm.Mappings.ListOf
label="dorm.Mappings.ListOf"}

#### **Hierarchy** {#hierarchy-65 .unnumbered}

ListOf $>$ TCustomAttribute

#### **Properties** {#properties-12 .unnumbered}

[\[dorm.Mappings.ListOf-Value\]]{#dorm.Mappings.ListOf-Value
label="dorm.Mappings.ListOf-Value"}

public property Value: string read FValue;

#### **Methods** {#methods-59 .unnumbered}

##### Create {#create-25 .unnumbered}

[\[dorm.Mappings.ListOf-Create\]]{#dorm.Mappings.ListOf-Create
label="dorm.Mappings.ListOf-Create"}

public constructor Create(const ADefaultValue: string);

### **TCustomRelationAttribute Class** {#tcustomrelationattribute-class .unnumbered}

### TCustomRelationAttribute Class {#tcustomrelationattribute-class-1 .unnumbered}

[\[dorm.Mappings.TCustomRelationAttribute\]]{#dorm.Mappings.TCustomRelationAttribute
label="dorm.Mappings.TCustomRelationAttribute"}

#### **Hierarchy** {#hierarchy-66 .unnumbered}

TCustomRelationAttribute $>$ TCustomAttribute

#### **Properties** {#properties-13 .unnumbered}

[\[dorm.Mappings.TCustomRelationAttribute-ChildPropertyName\]]{#dorm.Mappings.TCustomRelationAttribute-ChildPropertyName
label="dorm.Mappings.TCustomRelationAttribute-ChildPropertyName"}

public property ChildPropertyName: string read FChildPropertyName;

[\[dorm.Mappings.TCustomRelationAttribute-LazyLoad\]]{#dorm.Mappings.TCustomRelationAttribute-LazyLoad
label="dorm.Mappings.TCustomRelationAttribute-LazyLoad"}

public property LazyLoad: boolean read FLazyLoad;

#### **Methods** {#methods-60 .unnumbered}

##### Create {#create-26 .unnumbered}

[\[dorm.Mappings.TCustomRelationAttribute-Create\]]{#dorm.Mappings.TCustomRelationAttribute-Create
label="dorm.Mappings.TCustomRelationAttribute-Create"}

public constructor Create(const AChildPropertyName: string; ALazyLoad:
boolean = False);

### **Lazy Class** {#lazy-class .unnumbered}

### Lazy Class {#lazy-class-1 .unnumbered}

[\[dorm.Mappings.Lazy\]]{#dorm.Mappings.Lazy label="dorm.Mappings.Lazy"}

#### **Hierarchy** {#hierarchy-67 .unnumbered}

Lazy $>$ TCustomAttribute

### **HasOne Class** {#hasone-class .unnumbered}

### HasOne Class {#hasone-class-1 .unnumbered}

[\[dorm.Mappings.HasOne\]]{#dorm.Mappings.HasOne
label="dorm.Mappings.HasOne"}

#### **Hierarchy** {#hierarchy-68 .unnumbered}

HasOne $>$

TCustomRelationAttribute

([\[dorm.Mappings.TCustomRelationAttribute\]](#dorm.Mappings.TCustomRelationAttribute){reference-type="ref"
reference="dorm.Mappings.TCustomRelationAttribute"}) $>$
TCustomAttribute

### **HasMany Class** {#hasmany-class .unnumbered}

### HasMany Class {#hasmany-class-1 .unnumbered}

[\[dorm.Mappings.HasMany\]]{#dorm.Mappings.HasMany
label="dorm.Mappings.HasMany"}

#### **Hierarchy** {#hierarchy-69 .unnumbered}

HasMany $>$

TCustomRelationAttribute

([\[dorm.Mappings.TCustomRelationAttribute\]](#dorm.Mappings.TCustomRelationAttribute){reference-type="ref"
reference="dorm.Mappings.TCustomRelationAttribute"}) $>$
TCustomAttribute

### **BelongsTo Class** {#belongsto-class .unnumbered}

### BelongsTo Class {#belongsto-class-1 .unnumbered}

[\[dorm.Mappings.BelongsTo\]]{#dorm.Mappings.BelongsTo
label="dorm.Mappings.BelongsTo"}

#### **Hierarchy** {#hierarchy-70 .unnumbered}

BelongsTo $>$ TCustomAttribute

#### **Properties** {#properties-14 .unnumbered}

[\[dorm.Mappings.BelongsTo-RefPropertyName\]]{#dorm.Mappings.BelongsTo-RefPropertyName
label="dorm.Mappings.BelongsTo-RefPropertyName"}

public property RefPropertyName: string read FRefPropertyName;

[\[dorm.Mappings.BelongsTo-LazyLoad\]]{#dorm.Mappings.BelongsTo-LazyLoad
label="dorm.Mappings.BelongsTo-LazyLoad"}

public property LazyLoad: boolean read FLazyLoad;

#### **Methods** {#methods-61 .unnumbered}

##### Create {#create-27 .unnumbered}

[\[dorm.Mappings.BelongsTo-Create\]]{#dorm.Mappings.BelongsTo-Create
label="dorm.Mappings.BelongsTo-Create"}

public constructor Create(const ARefPropertyName: string; ALazyLoad:
boolean = False);

### **Id Class** {#id-class .unnumbered}

### Id Class {#id-class-1 .unnumbered}

[\[dorm.Mappings.Id\]]{#dorm.Mappings.Id label="dorm.Mappings.Id"}

#### **Hierarchy** {#hierarchy-71 .unnumbered}

Id $>$ TCustomAttribute

#### **Properties** {#properties-15 .unnumbered}

[\[dorm.Mappings.Id-IsFK\]]{#dorm.Mappings.Id-IsFK
label="dorm.Mappings.Id-IsFK"}

public property IsFK : boolean read FIsFK;

#### **Methods** {#methods-62 .unnumbered}

##### Create {#create-28 .unnumbered}

[\[dorm.Mappings.Id-Create\]]{#dorm.Mappings.Id-Create
label="dorm.Mappings.Id-Create"}

public constructor Create(\_isFK : boolean = false);

### **Transient Class** {#transient-class .unnumbered}

### Transient Class {#transient-class-1 .unnumbered}

[\[dorm.Mappings.Transient\]]{#dorm.Mappings.Transient
label="dorm.Mappings.Transient"}

#### **Hierarchy** {#hierarchy-72 .unnumbered}

Transient $>$ TCustomAttribute

### **TMappingCache Record** {#tmappingcache-record .unnumbered}

### TMappingCache Record {#tmappingcache-record-1 .unnumbered}

[\[dorm.Mappings.TMappingCache\]]{#dorm.Mappings.TMappingCache
label="dorm.Mappings.TMappingCache"}

#### **Fields** {#fields-18 .unnumbered}

[\[dorm.Mappings.TMappingCache-RTTIField\]]{#dorm.Mappings.TMappingCache-RTTIField
label="dorm.Mappings.TMappingCache-RTTIField"}

RTTIField: TRttiField;

[\[dorm.Mappings.TMappingCache-RTTIProp\]]{#dorm.Mappings.TMappingCache-RTTIProp
label="dorm.Mappings.TMappingCache-RTTIProp"}

RTTIProp: TRttiProperty;

### **TMappingField Class** {#tmappingfield-class .unnumbered}

### TMappingField Class {#tmappingfield-class-1 .unnumbered}

[\[dorm.Mappings.TMappingField\]]{#dorm.Mappings.TMappingField
label="dorm.Mappings.TMappingField"}

#### **Hierarchy** {#hierarchy-73 .unnumbered}

TMappingField $>$ TObject

#### **Properties** {#properties-16 .unnumbered}

[\[dorm.Mappings.TMappingField-name\]]{#dorm.Mappings.TMappingField-name
label="dorm.Mappings.TMappingField-name"}

public property name: string read FName write FName;

[\[dorm.Mappings.TMappingField-FieldName\]]{#dorm.Mappings.TMappingField-FieldName
label="dorm.Mappings.TMappingField-FieldName"}

public property FieldName: string read FFieldName write FFieldName;

[\[dorm.Mappings.TMappingField-FieldType\]]{#dorm.Mappings.TMappingField-FieldType
label="dorm.Mappings.TMappingField-FieldType"}

public property FieldType: string read FFieldType write FFieldType;

[\[dorm.Mappings.TMappingField-DefaultValue\]]{#dorm.Mappings.TMappingField-DefaultValue
label="dorm.Mappings.TMappingField-DefaultValue"}

public property DefaultValue: string read FDefaultValue write
FDefaultValue;

[\[dorm.Mappings.TMappingField-Size\]]{#dorm.Mappings.TMappingField-Size
label="dorm.Mappings.TMappingField-Size"}

public property Size: Cardinal read FSize write FSize;

[\[dorm.Mappings.TMappingField-Precision\]]{#dorm.Mappings.TMappingField-Precision
label="dorm.Mappings.TMappingField-Precision"}

public property Precision: Cardinal read FPrecision write FPrecision;

[\[dorm.Mappings.TMappingField-IndexType\]]{#dorm.Mappings.TMappingField-IndexType
label="dorm.Mappings.TMappingField-IndexType"}

public property IndexType: TdormIndexType read FIndexType write
FIndexType;

[\[dorm.Mappings.TMappingField-IsPK\]]{#dorm.Mappings.TMappingField-IsPK
label="dorm.Mappings.TMappingField-IsPK"}

public property IsPK: boolean read FPK write FPK;

[\[dorm.Mappings.TMappingField-IsFK\]]{#dorm.Mappings.TMappingField-IsFK
label="dorm.Mappings.TMappingField-IsFK"}

public property IsFK: boolean read FIsFK write SetIsFK;

[\[dorm.Mappings.TMappingField-RTTICache\]]{#dorm.Mappings.TMappingField-RTTICache
label="dorm.Mappings.TMappingField-RTTICache"}

public property RTTICache: TMappingCache read FRTTICache write
FRTTICache;

[\[dorm.Mappings.TMappingField-Nullable\]]{#dorm.Mappings.TMappingField-Nullable
label="dorm.Mappings.TMappingField-Nullable"}

public property Nullable: boolean read FNullable write SetNullable;

#### **Methods** {#methods-63 .unnumbered}

##### Create {#create-29 .unnumbered}

[\[dorm.Mappings.TMappingField-Create\]]{#dorm.Mappings.TMappingField-Create
label="dorm.Mappings.TMappingField-Create"}

public constructor Create;

##### Assign {#assign .unnumbered}

[\[dorm.Mappings.TMappingField-Assign\]]{#dorm.Mappings.TMappingField-Assign
label="dorm.Mappings.TMappingField-Assign"}

public procedure Assign(Source: TMappingField);

##### ToString {#tostring .unnumbered}

[\[dorm.Mappings.TMappingField-ToString\]]{#dorm.Mappings.TMappingField-ToString
label="dorm.Mappings.TMappingField-ToString"}

public function ToString: string; override;

### **TMappingRelation Class** {#tmappingrelation-class .unnumbered}

### TMappingRelation Class {#tmappingrelation-class-1 .unnumbered}

[\[dorm.Mappings.TMappingRelation\]]{#dorm.Mappings.TMappingRelation
label="dorm.Mappings.TMappingRelation"}

#### **Hierarchy** {#hierarchy-74 .unnumbered}

TMappingRelation $>$ TObject

#### **Properties** {#properties-17 .unnumbered}

[\[dorm.Mappings.TMappingRelation-name\]]{#dorm.Mappings.TMappingRelation-name
label="dorm.Mappings.TMappingRelation-name"}

public property name: string read FName write FName;

[\[dorm.Mappings.TMappingRelation-ChildClassName\]]{#dorm.Mappings.TMappingRelation-ChildClassName
label="dorm.Mappings.TMappingRelation-ChildClassName"}

public property ChildClassName: string read FChildClassName write
FChildClassName;

[\[dorm.Mappings.TMappingRelation-ChildFieldName\]]{#dorm.Mappings.TMappingRelation-ChildFieldName
label="dorm.Mappings.TMappingRelation-ChildFieldName"}

public property ChildFieldName: string read FChildFieldName write
FChildFieldName;

[\[dorm.Mappings.TMappingRelation-LazyLoad\]]{#dorm.Mappings.TMappingRelation-LazyLoad
label="dorm.Mappings.TMappingRelation-LazyLoad"}

public property LazyLoad: boolean read FLazyLoad write FLazyLoad;

[\[dorm.Mappings.TMappingRelation-RTTICache\]]{#dorm.Mappings.TMappingRelation-RTTICache
label="dorm.Mappings.TMappingRelation-RTTICache"}

public property RTTICache: TMappingCache read FRTTICache write
FRTTICache;

#### **Methods** {#methods-64 .unnumbered}

##### Assign {#assign-1 .unnumbered}

[\[dorm.Mappings.TMappingRelation-Assign\]]{#dorm.Mappings.TMappingRelation-Assign
label="dorm.Mappings.TMappingRelation-Assign"}

public procedure Assign(Source: TMappingRelation);

### **TMappingBelongsTo Class** {#tmappingbelongsto-class .unnumbered}

### TMappingBelongsTo Class {#tmappingbelongsto-class-1 .unnumbered}

[\[dorm.Mappings.TMappingBelongsTo\]]{#dorm.Mappings.TMappingBelongsTo
label="dorm.Mappings.TMappingBelongsTo"}

#### **Hierarchy** {#hierarchy-75 .unnumbered}

TMappingBelongsTo $>$ TObject

#### **Properties** {#properties-18 .unnumbered}

[\[dorm.Mappings.TMappingBelongsTo-name\]]{#dorm.Mappings.TMappingBelongsTo-name
label="dorm.Mappings.TMappingBelongsTo-name"}

public property name: string read FName write FName;

[\[dorm.Mappings.TMappingBelongsTo-OwnerClassName\]]{#dorm.Mappings.TMappingBelongsTo-OwnerClassName
label="dorm.Mappings.TMappingBelongsTo-OwnerClassName"}

public property OwnerClassName: string read FOwnerClassName write
FOwnerClassName;

[\[dorm.Mappings.TMappingBelongsTo-RefFieldName\]]{#dorm.Mappings.TMappingBelongsTo-RefFieldName
label="dorm.Mappings.TMappingBelongsTo-RefFieldName"}

public property RefFieldName: string read FRefFieldName write
FRefFieldName;

[\[dorm.Mappings.TMappingBelongsTo-LazyLoad\]]{#dorm.Mappings.TMappingBelongsTo-LazyLoad
label="dorm.Mappings.TMappingBelongsTo-LazyLoad"}

public property LazyLoad: boolean read FLazyLoad write FLazyLoad;

[\[dorm.Mappings.TMappingBelongsTo-RTTICache\]]{#dorm.Mappings.TMappingBelongsTo-RTTICache
label="dorm.Mappings.TMappingBelongsTo-RTTICache"}

public property RTTICache: TMappingCache read FRTTICache write
FRTTICache;

#### **Methods** {#methods-65 .unnumbered}

##### Assign {#assign-2 .unnumbered}

[\[dorm.Mappings.TMappingBelongsTo-Assign\]]{#dorm.Mappings.TMappingBelongsTo-Assign
label="dorm.Mappings.TMappingBelongsTo-Assign"}

public procedure Assign(Source: TMappingBelongsTo);

### **TMappingFieldList Class** {#tmappingfieldlist-class .unnumbered}

### TMappingFieldList Class {#tmappingfieldlist-class-1 .unnumbered}

[\[dorm.Mappings.TMappingFieldList\]]{#dorm.Mappings.TMappingFieldList
label="dorm.Mappings.TMappingFieldList"}

#### **Hierarchy** {#hierarchy-76 .unnumbered}

TMappingFieldList $>$ TObjectList

### **TMappingRelationList Class** {#tmappingrelationlist-class .unnumbered}

### TMappingRelationList Class {#tmappingrelationlist-class-1 .unnumbered}

[\[dorm.Mappings.TMappingRelationList\]]{#dorm.Mappings.TMappingRelationList
label="dorm.Mappings.TMappingRelationList"}

#### **Hierarchy** {#hierarchy-77 .unnumbered}

TMappingRelationList $>$ TObjectList

### **TMappingBelongsToList Class** {#tmappingbelongstolist-class .unnumbered}

### TMappingBelongsToList Class {#tmappingbelongstolist-class-1 .unnumbered}

[\[dorm.Mappings.TMappingBelongsToList\]]{#dorm.Mappings.TMappingBelongsToList
label="dorm.Mappings.TMappingBelongsToList"}

#### **Hierarchy** {#hierarchy-78 .unnumbered}

TMappingBelongsToList $>$ TObjectList

### **TMappingTable Class** {#tmappingtable-class .unnumbered}

### TMappingTable Class {#tmappingtable-class-1 .unnumbered}

[\[dorm.Mappings.TMappingTable\]]{#dorm.Mappings.TMappingTable
label="dorm.Mappings.TMappingTable"}

#### **Hierarchy** {#hierarchy-79 .unnumbered}

TMappingTable $>$ TObject

#### **Properties** {#properties-19 .unnumbered}

[\[dorm.Mappings.TMappingTable-package\]]{#dorm.Mappings.TMappingTable-package
label="dorm.Mappings.TMappingTable-package"}

public property package: string read FPackage write FPackage;

[\[dorm.Mappings.TMappingTable-TableName\]]{#dorm.Mappings.TMappingTable-TableName
label="dorm.Mappings.TMappingTable-TableName"}

public property TableName: string read FTableName write FTableName;

[\[dorm.Mappings.TMappingTable-Id\]]{#dorm.Mappings.TMappingTable-Id
label="dorm.Mappings.TMappingTable-Id"}

public property Id: TMappingField read GetId;

[\[dorm.Mappings.TMappingTable-Fields\]]{#dorm.Mappings.TMappingTable-Fields
label="dorm.Mappings.TMappingTable-Fields"}

public property Fields: TMappingFieldList read FFields;

[\[dorm.Mappings.TMappingTable-HasManyList\]]{#dorm.Mappings.TMappingTable-HasManyList
label="dorm.Mappings.TMappingTable-HasManyList"}

public property HasManyList: TMappingRelationList read FHasManyList;

[\[dorm.Mappings.TMappingTable-HasOneList\]]{#dorm.Mappings.TMappingTable-HasOneList
label="dorm.Mappings.TMappingTable-HasOneList"}

public property HasOneList: TMappingRelationList read FHasOneList;

[\[dorm.Mappings.TMappingTable-BelongsToList\]]{#dorm.Mappings.TMappingTable-BelongsToList
label="dorm.Mappings.TMappingTable-BelongsToList"}

public property BelongsToList: TMappingBelongsToList read
FBelongsToList;

#### **Methods** {#methods-66 .unnumbered}

##### Create {#create-30 .unnumbered}

[\[dorm.Mappings.TMappingTable-Create\]]{#dorm.Mappings.TMappingTable-Create
label="dorm.Mappings.TMappingTable-Create"}

public constructor Create;

##### Destroy {#destroy-18 .unnumbered}

[\[dorm.Mappings.TMappingTable-Destroy\]]{#dorm.Mappings.TMappingTable-Destroy
label="dorm.Mappings.TMappingTable-Destroy"}

public destructor Destroy; override;

##### FindByName {#findbyname .unnumbered}

[\[dorm.Mappings.TMappingTable-FindByName\]]{#dorm.Mappings.TMappingTable-FindByName
label="dorm.Mappings.TMappingTable-FindByName"}

public function FindByName(const AName: string): TMappingField;

##### FindHasOneByName {#findhasonebyname .unnumbered}

[\[dorm.Mappings.TMappingTable-FindHasOneByName\]]{#dorm.Mappings.TMappingTable-FindHasOneByName
label="dorm.Mappings.TMappingTable-FindHasOneByName"}

public function FindHasOneByName(const AName: string): TMappingRelation;

##### FindHasManyByName {#findhasmanybyname .unnumbered}

[\[dorm.Mappings.TMappingTable-FindHasManyByName\]]{#dorm.Mappings.TMappingTable-FindHasManyByName
label="dorm.Mappings.TMappingTable-FindHasManyByName"}

public function FindHasManyByName(const AName: string):
TMappingRelation;

##### FindBelongsToByName {#findbelongstobyname .unnumbered}

[\[dorm.Mappings.TMappingTable-FindBelongsToByName\]]{#dorm.Mappings.TMappingTable-FindBelongsToByName
label="dorm.Mappings.TMappingTable-FindBelongsToByName"}

public function FindBelongsToByName(const AName: string):
TMappingBelongsTo;

##### AddField {#addfield .unnumbered}

[\[dorm.Mappings.TMappingTable-AddField\]]{#dorm.Mappings.TMappingTable-AddField
label="dorm.Mappings.TMappingTable-AddField"}

public function AddField: TMappingField;

##### AddBelongsTo {#addbelongsto .unnumbered}

[\[dorm.Mappings.TMappingTable-AddBelongsTo\]]{#dorm.Mappings.TMappingTable-AddBelongsTo
label="dorm.Mappings.TMappingTable-AddBelongsTo"}

public function AddBelongsTo: TMappingBelongsTo;

##### AddHasMany {#addhasmany .unnumbered}

[\[dorm.Mappings.TMappingTable-AddHasMany\]]{#dorm.Mappings.TMappingTable-AddHasMany
label="dorm.Mappings.TMappingTable-AddHasMany"}

public function AddHasMany: TMappingRelation;

##### AddHasOne {#addhasone .unnumbered}

[\[dorm.Mappings.TMappingTable-AddHasOne\]]{#dorm.Mappings.TMappingTable-AddHasOne
label="dorm.Mappings.TMappingTable-AddHasOne"}

public function AddHasOne: TMappingRelation;

##### ToString {#tostring-1 .unnumbered}

[\[dorm.Mappings.TMappingTable-ToString\]]{#dorm.Mappings.TMappingTable-ToString
label="dorm.Mappings.TMappingTable-ToString"}

public function ToString: string; override;

Types
-----

### **TdormIndexType** {#tdormindextype .unnumbered}

### TdormIndexType {#tdormindextype-1 .unnumbered}

[\[dorm.Mappings-TdormIndexType\]]{#dorm.Mappings-TdormIndexType
label="dorm.Mappings-TdormIndexType"}

TdormIndexType = (\...);

Mapping classes

`itNone`

:   [\[dorm.Mappings-itNone\]]{#dorm.Mappings-itNone
    label="dorm.Mappings-itNone"}

`itIndex`

:   [\[dorm.Mappings-itIndex\]]{#dorm.Mappings-itIndex
    label="dorm.Mappings-itIndex"}

`itUnique`

:   [\[dorm.Mappings-itUnique\]]{#dorm.Mappings-itUnique
    label="dorm.Mappings-itUnique"}

### **TdormKeyType** {#tdormkeytype .unnumbered}

### TdormKeyType {#tdormkeytype-1 .unnumbered}

[\[dorm.Mappings-TdormKeyType\]]{#dorm.Mappings-TdormKeyType
label="dorm.Mappings-TdormKeyType"}

TdormKeyType = (\...);

`ktInteger`

:   [\[dorm.Mappings-ktInteger\]]{#dorm.Mappings-ktInteger
    label="dorm.Mappings-ktInteger"}

`ktString`

:   [\[dorm.Mappings-ktString\]]{#dorm.Mappings-ktString
    label="dorm.Mappings-ktString"}

Unit dorm.Mappings.Strategies {#dorm.Mappings.Strategies}
=============================

Overview
--------

\[\\texttt{\\begin{ttfamily}IMappingStrategy\\end{ttfamily} Interface}\]

:   

\[\\texttt{\\begin{ttfamily}ICacheMappingStrategy\\end{ttfamily} Interface}\]

:   

\[\\texttt{\\begin{ttfamily}TMappingTableMerger\\end{ttfamily} Class}\]

:   

\[\\texttt{\\begin{ttfamily}TCacheMappingStrategy\\end{ttfamily} Class}\]

:   

\[\\texttt{\\begin{ttfamily}TFileMappingStrategy\\end{ttfamily} Class}\]

:   

\[\\texttt{\\begin{ttfamily}TAttributesMappingStrategy\\end{ttfamily} Class}\]

:   

\[\\texttt{\\begin{ttfamily}TCoCMappingStrategy\\end{ttfamily} Class}\]

:   

Classes, Interfaces, Objects and Records
----------------------------------------

### **IMappingStrategy Interface** {#imappingstrategy-interface .unnumbered}

### IMappingStrategy Interface {#imappingstrategy-interface-1 .unnumbered}

[\[dorm.Mappings.Strategies.IMappingStrategy\]]{#dorm.Mappings.Strategies.IMappingStrategy
label="dorm.Mappings.Strategies.IMappingStrategy"}

#### **Hierarchy** {#hierarchy-80 .unnumbered}

IMappingStrategy $>$ IInterface

#### **Methods** {#methods-67 .unnumbered}

##### GetMapping {#getmapping-1 .unnumbered}

[\[dorm.Mappings.Strategies.IMappingStrategy-GetMapping\]]{#dorm.Mappings.Strategies.IMappingStrategy-GetMapping
label="dorm.Mappings.Strategies.IMappingStrategy-GetMapping"}

public procedure GetMapping(const AType: TRttiType; ATable:
TMappingTable);

### **ICacheMappingStrategy Interface** {#icachemappingstrategy-interface .unnumbered}

### ICacheMappingStrategy Interface {#icachemappingstrategy-interface-1 .unnumbered}

[\[dorm.Mappings.Strategies.ICacheMappingStrategy\]]{#dorm.Mappings.Strategies.ICacheMappingStrategy
label="dorm.Mappings.Strategies.ICacheMappingStrategy"}

#### **Hierarchy** {#hierarchy-81 .unnumbered}

ICacheMappingStrategy $>$ IInterface

#### **Methods** {#methods-68 .unnumbered}

##### GetMapping {#getmapping-2 .unnumbered}

[\[dorm.Mappings.Strategies.ICacheMappingStrategy-GetMapping\]]{#dorm.Mappings.Strategies.ICacheMappingStrategy-GetMapping
label="dorm.Mappings.Strategies.ICacheMappingStrategy-GetMapping"}

public function GetMapping(const AType: TRttiType): TMappingTable;

##### Add {#add-3 .unnumbered}

[\[dorm.Mappings.Strategies.ICacheMappingStrategy-Add\]]{#dorm.Mappings.Strategies.ICacheMappingStrategy-Add
label="dorm.Mappings.Strategies.ICacheMappingStrategy-Add"}

public procedure Add(const AMappingStrategy: IMappingStrategy);

### **TMappingTableMerger Class** {#tmappingtablemerger-class .unnumbered}

### TMappingTableMerger Class {#tmappingtablemerger-class-1 .unnumbered}

[\[dorm.Mappings.Strategies.TMappingTableMerger\]]{#dorm.Mappings.Strategies.TMappingTableMerger
label="dorm.Mappings.Strategies.TMappingTableMerger"}

#### **Hierarchy** {#hierarchy-82 .unnumbered}

TMappingTableMerger $>$ TObject

#### **Methods** {#methods-69 .unnumbered}

##### Merge {#merge .unnumbered}

[\[dorm.Mappings.Strategies.TMappingTableMerger-Merge\]]{#dorm.Mappings.Strategies.TMappingTableMerger-Merge
label="dorm.Mappings.Strategies.TMappingTableMerger-Merge"}

public procedure Merge(AOutput: TMappingTable; AInput: array of
TMappingTable);

### **TCacheMappingStrategy Class** {#tcachemappingstrategy-class .unnumbered}

### TCacheMappingStrategy Class {#tcachemappingstrategy-class-1 .unnumbered}

[\[dorm.Mappings.Strategies.TCacheMappingStrategy\]]{#dorm.Mappings.Strategies.TCacheMappingStrategy
label="dorm.Mappings.Strategies.TCacheMappingStrategy"}

#### **Hierarchy** {#hierarchy-83 .unnumbered}

TCacheMappingStrategy $>$ TInterfacedObject

#### **Methods** {#methods-70 .unnumbered}

##### Create {#create-31 .unnumbered}

[\[dorm.Mappings.Strategies.TCacheMappingStrategy-Create\]]{#dorm.Mappings.Strategies.TCacheMappingStrategy-Create
label="dorm.Mappings.Strategies.TCacheMappingStrategy-Create"}

public constructor Create;

##### Destroy {#destroy-19 .unnumbered}

[\[dorm.Mappings.Strategies.TCacheMappingStrategy-Destroy\]]{#dorm.Mappings.Strategies.TCacheMappingStrategy-Destroy
label="dorm.Mappings.Strategies.TCacheMappingStrategy-Destroy"}

public destructor Destroy; override;

### **TFileMappingStrategy Class** {#tfilemappingstrategy-class .unnumbered}

### TFileMappingStrategy Class {#tfilemappingstrategy-class-1 .unnumbered}

[\[dorm.Mappings.Strategies.TFileMappingStrategy\]]{#dorm.Mappings.Strategies.TFileMappingStrategy
label="dorm.Mappings.Strategies.TFileMappingStrategy"}

#### **Hierarchy** {#hierarchy-84 .unnumbered}

TFileMappingStrategy $>$ TInterfacedObject

#### **Methods** {#methods-71 .unnumbered}

##### Create {#create-32 .unnumbered}

[\[dorm.Mappings.Strategies.TFileMappingStrategy-Create\]]{#dorm.Mappings.Strategies.TFileMappingStrategy-Create
label="dorm.Mappings.Strategies.TFileMappingStrategy-Create"}

public constructor Create(const AJsonMapping: ISuperObject);

### **TAttributesMappingStrategy Class** {#tattributesmappingstrategy-class .unnumbered}

### TAttributesMappingStrategy Class {#tattributesmappingstrategy-class-1 .unnumbered}

[\[dorm.Mappings.Strategies.TAttributesMappingStrategy\]]{#dorm.Mappings.Strategies.TAttributesMappingStrategy
label="dorm.Mappings.Strategies.TAttributesMappingStrategy"}

#### **Hierarchy** {#hierarchy-85 .unnumbered}

TAttributesMappingStrategy $>$ TInterfacedObject

### **TCoCMappingStrategy Class** {#tcocmappingstrategy-class .unnumbered}

### TCoCMappingStrategy Class {#tcocmappingstrategy-class-1 .unnumbered}

[\[dorm.Mappings.Strategies.TCoCMappingStrategy\]]{#dorm.Mappings.Strategies.TCoCMappingStrategy
label="dorm.Mappings.Strategies.TCoCMappingStrategy"}

#### **Hierarchy** {#hierarchy-86 .unnumbered}

TCoCMappingStrategy $>$ TInterfacedObject

Unit dorm.ObjectStatus {#dorm.ObjectStatus}
======================

Types
-----

### **TdormObjectStatus** {#tdormobjectstatus .unnumbered}

### TdormObjectStatus {#tdormobjectstatus-1 .unnumbered}

[\[dorm.ObjectStatus-TdormObjectStatus\]]{#dorm.ObjectStatus-TdormObjectStatus
label="dorm.ObjectStatus-TdormObjectStatus"}

TdormObjectStatus = (\...);

`osDirty = 0`

:   [\[dorm.ObjectStatus-osDirty\]]{#dorm.ObjectStatus-osDirty
    label="dorm.ObjectStatus-osDirty"}

`osClean = 1`

:   [\[dorm.ObjectStatus-osClean\]]{#dorm.ObjectStatus-osClean
    label="dorm.ObjectStatus-osClean"}

`osUnknown = 2`

:   [\[dorm.ObjectStatus-osUnknown\]]{#dorm.ObjectStatus-osUnknown
    label="dorm.ObjectStatus-osUnknown"}

`osDeleted = 3`

:   [\[dorm.ObjectStatus-osDeleted\]]{#dorm.ObjectStatus-osDeleted
    label="dorm.ObjectStatus-osDeleted"}

Unit dorm.Query {#dorm.Query}
===============

Overview
--------

\[\\texttt{\\begin{ttfamily}TdormParameter\\end{ttfamily} Class}\]

:   

\[\\texttt{\\begin{ttfamily}ISQLable\\end{ttfamily} Interface}\]

:   

\[\\texttt{\\begin{ttfamily}IdormSession\\end{ttfamily} Interface}\]

:   

\[\\texttt{\\begin{ttfamily}TSelect\\end{ttfamily} Class}\]

:   

\[\\texttt{\\begin{ttfamily}TJoin\\end{ttfamily} Class}\]

:   

\[\\texttt{\\begin{ttfamily}TFrom\\end{ttfamily} Class}\]

:   

\[\\texttt{\\begin{ttfamily}TDSQLParser\\end{ttfamily} Class}\]

:   

\[\\texttt{\\begin{ttfamily}TSQLCustomCriteria\\end{ttfamily} Class}\]

:   

```{=html}
<!-- -->
```

`Select`

:   

Classes, Interfaces, Objects and Records
----------------------------------------

### **TdormParameter Class** {#tdormparameter-class .unnumbered}

### TdormParameter Class {#tdormparameter-class-1 .unnumbered}

[\[dorm.Query.TdormParameter\]]{#dorm.Query.TdormParameter
label="dorm.Query.TdormParameter"}

#### **Hierarchy** {#hierarchy-87 .unnumbered}

TdormParameter $>$ TObject

#### **Properties** {#properties-20 .unnumbered}

[\[dorm.Query.TdormParameter-Strategy\]]{#dorm.Query.TdormParameter-Strategy
label="dorm.Query.TdormParameter-Strategy"}

public property Strategy: IdormPersistStrategy read FStrategy write
SetStrategy;

#### **Methods** {#methods-72 .unnumbered}

##### Create {#create-33 .unnumbered}

[\[dorm.Query.TdormParameter-Create\]]{#dorm.Query.TdormParameter-Create
label="dorm.Query.TdormParameter-Create"}

public constructor Create(AParameterType: TdormParameterType; AValue:
TValue);

##### AsString {#asstring .unnumbered}

[\[dorm.Query.TdormParameter-AsString\]]{#dorm.Query.TdormParameter-AsString
label="dorm.Query.TdormParameter-AsString"}

public function AsString(AMapping: ICacheMappingStrategy; AStrategy:
IdormPersistStrategy): string;

### **ISQLable Interface** {#isqlable-interface .unnumbered}

### ISQLable Interface {#isqlable-interface-1 .unnumbered}

[\[dorm.Query.ISQLable\]]{#dorm.Query.ISQLable
label="dorm.Query.ISQLable"}

#### **Hierarchy** {#hierarchy-88 .unnumbered}

ISQLable $>$ IInterface

#### **Methods** {#methods-73 .unnumbered}

##### ToSQL {#tosql .unnumbered}

[\[dorm.Query.ISQLable-ToSQL\]]{#dorm.Query.ISQLable-ToSQL
label="dorm.Query.ISQLable-ToSQL"}

public function ToSQL(AMappingStrategy: ICacheMappingStrategy;
AStrategy: IdormPersistStrategy): ICustomCriteria;

### **IdormSession Interface** {#idormsession-interface .unnumbered}

### IdormSession Interface {#idormsession-interface-1 .unnumbered}

[\[dorm.Query.IdormSession\]]{#dorm.Query.IdormSession
label="dorm.Query.IdormSession"}

#### **Hierarchy** {#hierarchy-89 .unnumbered}

IdormSession $>$ IInvokable

#### **Methods** {#methods-74 .unnumbered}

##### CopyObject {#copyobject-1 .unnumbered}

[\[dorm.Query.IdormSession-CopyObject\]]{#dorm.Query.IdormSession-CopyObject
label="dorm.Query.IdormSession-CopyObject"}

public procedure CopyObject(SourceObject, TargetObject: TObject);

##### OIDIsSet {#oidisset-1 .unnumbered}

[\[dorm.Query.IdormSession-OIDIsSet\]]{#dorm.Query.IdormSession-OIDIsSet
label="dorm.Query.IdormSession-OIDIsSet"}

public function OIDIsSet(AObject: TObject): boolean;

##### ClearOID {#clearoid-1 .unnumbered}

[\[dorm.Query.IdormSession-ClearOID\]]{#dorm.Query.IdormSession-ClearOID
label="dorm.Query.IdormSession-ClearOID"}

public procedure ClearOID(AObject: TObject);

##### Persist {#persist-2 .unnumbered}

[\[dorm.Query.IdormSession-Persist\]]{#dorm.Query.IdormSession-Persist
label="dorm.Query.IdormSession-Persist"}

public function Persist(AObject: TObject): TObject;

##### PersistCollection {#persistcollection-3 .unnumbered}

[\[dorm.Query.IdormSession-PersistCollection\]]{#dorm.Query.IdormSession-PersistCollection
label="dorm.Query.IdormSession-PersistCollection"}

public function PersistCollection(ACollection: TObject): TObject;

##### SetObjectStatus {#setobjectstatus-2 .unnumbered}

[\[dorm.Query.IdormSession-SetObjectStatus\]]{#dorm.Query.IdormSession-SetObjectStatus
label="dorm.Query.IdormSession-SetObjectStatus"}

public procedure SetObjectStatus(AObject: TObject; AStatus:
TdormObjectStatus; ARaiseExceptionIfNotExists: boolean = true);

##### IsDirty {#isdirty-2 .unnumbered}

[\[dorm.Query.IdormSession-IsDirty\]]{#dorm.Query.IdormSession-IsDirty
label="dorm.Query.IdormSession-IsDirty"}

public function IsDirty(AObject: TObject): boolean;

##### IsClean {#isclean-2 .unnumbered}

[\[dorm.Query.IdormSession-IsClean\]]{#dorm.Query.IdormSession-IsClean
label="dorm.Query.IdormSession-IsClean"}

public function IsClean(AObject: TObject): boolean;

##### IsUnknown {#isunknown-2 .unnumbered}

[\[dorm.Query.IdormSession-IsUnknown\]]{#dorm.Query.IdormSession-IsUnknown
label="dorm.Query.IdormSession-IsUnknown"}

public function IsUnknown(AObject: TObject): boolean;

##### LoadRelations {#loadrelations-2 .unnumbered}

[\[dorm.Query.IdormSession-LoadRelations\]]{#dorm.Query.IdormSession-LoadRelations
label="dorm.Query.IdormSession-LoadRelations"}

public procedure LoadRelations(AObject: TObject; ARelationsSet:
TdormRelations = \[drBelongsTo, drHasMany, drHasOne\];
AConsiderLazyLoading: boolean = true); overload;

##### LoadRelationsForEachElement {#loadrelationsforeachelement-2 .unnumbered}

[\[dorm.Query.IdormSession-LoadRelationsForEachElement\]]{#dorm.Query.IdormSession-LoadRelationsForEachElement
label="dorm.Query.IdormSession-LoadRelationsForEachElement"}

public procedure LoadRelationsForEachElement(AList: TObject;
ARelationsSet: TdormRelations = \[drBelongsTo, drHasMany, drHasOne\];
AConsiderLazyLoading: boolean = true); overload;

##### Load {#load-20 .unnumbered}

[\[dorm.Query.IdormSession-Load\]]{#dorm.Query.IdormSession-Load
label="dorm.Query.IdormSession-Load"}

public function Load(ATypeInfo: PTypeInfo; const Value: TValue; AObject:
TObject) : boolean; overload;

Load methods

##### Load {#load-21 .unnumbered}

[\[dorm.Query.IdormSession-Load\]]{#dorm.Query.IdormSession-Load
label="dorm.Query.IdormSession-Load"}

public function Load(AClassType: TClass; Criteria: ICriteria; out
AObject: TObject) : boolean; overload;

##### Load {#load-22 .unnumbered}

[\[dorm.Query.IdormSession-Load\]]{#dorm.Query.IdormSession-Load
label="dorm.Query.IdormSession-Load"}

public function Load(ATypeInfo: PTypeInfo; const Value: TValue):
TObject; overload;

##### Load {#load-23 .unnumbered}

[\[dorm.Query.IdormSession-Load\]]{#dorm.Query.IdormSession-Load
label="dorm.Query.IdormSession-Load"}

public function Load(APTypeInfo: PTypeInfo; ASQLable: ISQLable):
TObject; overload;

##### LoadList {#loadlist-10 .unnumbered}

[\[dorm.Query.IdormSession-LoadList\]]{#dorm.Query.IdormSession-LoadList
label="dorm.Query.IdormSession-LoadList"}

public procedure LoadList(AClassType: TClass; Criteria: ICriteria;
ACollection: TObject); overload;

##### LoadList {#loadlist-11 .unnumbered}

[\[dorm.Query.IdormSession-LoadList\]]{#dorm.Query.IdormSession-LoadList
label="dorm.Query.IdormSession-LoadList"}

public function LoadList(AClassType: TClass; Criteria: ICriteria = nil):
TObjectList$<$TObject$>$; overload;

##### FillListSQL {#filllistsql-2 .unnumbered}

[\[dorm.Query.IdormSession-FillListSQL\]]{#dorm.Query.IdormSession-FillListSQL
label="dorm.Query.IdormSession-FillListSQL"}

public procedure FillListSQL(APTypeInfo: PTypeInfo; ACollection:
TObject; ASQLable: ISQLable); overload;

##### FillList {#filllist-3 .unnumbered}

[\[dorm.Query.IdormSession-FillList\]]{#dorm.Query.IdormSession-FillList
label="dorm.Query.IdormSession-FillList"}

public procedure FillList(APTypeInfo: PTypeInfo; ACollection: TObject;
ACriteria: ICriteria = nil); overload;

##### ExecuteCommand {#executecommand-5 .unnumbered}

[\[dorm.Query.IdormSession-ExecuteCommand\]]{#dorm.Query.IdormSession-ExecuteCommand
label="dorm.Query.IdormSession-ExecuteCommand"}

public function ExecuteCommand(ACommand: IdormCommand): Int64;

COMMANDERS

##### EnableLazyLoad {#enablelazyload-2 .unnumbered}

[\[dorm.Query.IdormSession-EnableLazyLoad\]]{#dorm.Query.IdormSession-EnableLazyLoad
label="dorm.Query.IdormSession-EnableLazyLoad"}

public procedure EnableLazyLoad(AClass: TClass; const APropertyName:
string);

Other stuff

##### DisableLazyLoad {#disablelazyload-2 .unnumbered}

[\[dorm.Query.IdormSession-DisableLazyLoad\]]{#dorm.Query.IdormSession-DisableLazyLoad
label="dorm.Query.IdormSession-DisableLazyLoad"}

public procedure DisableLazyLoad(AClass: TClass; const APropertyName:
string);

##### Count {#count-12 .unnumbered}

[\[dorm.Query.IdormSession-Count\]]{#dorm.Query.IdormSession-Count
label="dorm.Query.IdormSession-Count"}

public function Count(AClassType: TClass; ACriteria: ICriteria = nil):
Int64;

##### DeleteAll {#deleteall-7 .unnumbered}

[\[dorm.Query.IdormSession-DeleteAll\]]{#dorm.Query.IdormSession-DeleteAll
label="dorm.Query.IdormSession-DeleteAll"}

public procedure DeleteAll(AClassType: TClass);

##### StartTransaction {#starttransaction-9 .unnumbered}

[\[dorm.Query.IdormSession-StartTransaction\]]{#dorm.Query.IdormSession-StartTransaction
label="dorm.Query.IdormSession-StartTransaction"}

public procedure StartTransaction;

transaction

##### Commit {#commit-6 .unnumbered}

[\[dorm.Query.IdormSession-Commit\]]{#dorm.Query.IdormSession-Commit
label="dorm.Query.IdormSession-Commit"}

public procedure Commit(RestartAfterCommit: boolean = false);

##### Rollback {#rollback-6 .unnumbered}

[\[dorm.Query.IdormSession-Rollback\]]{#dorm.Query.IdormSession-Rollback
label="dorm.Query.IdormSession-Rollback"}

public procedure Rollback;

##### IsInTransaction {#isintransaction-1 .unnumbered}

[\[dorm.Query.IdormSession-IsInTransaction\]]{#dorm.Query.IdormSession-IsInTransaction
label="dorm.Query.IdormSession-IsInTransaction"}

public function IsInTransaction: boolean;

### **TSelect Class** {#tselect-class .unnumbered}

### TSelect Class {#tselect-class-1 .unnumbered}

[\[dorm.Query.TSelect\]]{#dorm.Query.TSelect label="dorm.Query.TSelect"}

#### **Hierarchy** {#hierarchy-90 .unnumbered}

TSelect $>$ TInterfacedObject

#### **Methods** {#methods-75 .unnumbered}

##### Create {#create-34 .unnumbered}

[\[dorm.Query.TSelect-Create\]]{#dorm.Query.TSelect-Create
label="dorm.Query.TSelect-Create"}

protected constructor Create; virtual;

##### ToSQL {#tosql-1 .unnumbered}

[\[dorm.Query.TSelect-ToSQL\]]{#dorm.Query.TSelect-ToSQL
label="dorm.Query.TSelect-ToSQL"}

public function ToSQL(AMappingStrategy: ICacheMappingStrategy;
AStrategy: IdormPersistStrategy): ICustomCriteria;

##### All {#all .unnumbered}

[\[dorm.Query.TSelect-All\]]{#dorm.Query.TSelect-All
label="dorm.Query.TSelect-All"}

public function All: TSelect;

##### Distinct {#distinct .unnumbered}

[\[dorm.Query.TSelect-Distinct\]]{#dorm.Query.TSelect-Distinct
label="dorm.Query.TSelect-Distinct"}

public function Distinct: TSelect;

##### From {#from .unnumbered}

[\[dorm.Query.TSelect-From\]]{#dorm.Query.TSelect-From
label="dorm.Query.TSelect-From"}

public function From(AEntity: TClass): TFrom;

##### Destroy {#destroy-20 .unnumbered}

[\[dorm.Query.TSelect-Destroy\]]{#dorm.Query.TSelect-Destroy
label="dorm.Query.TSelect-Destroy"}

public destructor Destroy; override;

### **TJoin Class** {#tjoin-class .unnumbered}

### TJoin Class {#tjoin-class-1 .unnumbered}

[\[dorm.Query.TJoin\]]{#dorm.Query.TJoin label="dorm.Query.TJoin"}

#### **Hierarchy** {#hierarchy-91 .unnumbered}

TJoin $>$ TInterfacedObject

#### **Methods** {#methods-76 .unnumbered}

##### ToSQL {#tosql-2 .unnumbered}

[\[dorm.Query.TJoin-ToSQL\]]{#dorm.Query.TJoin-ToSQL
label="dorm.Query.TJoin-ToSQL"}

public function ToSQL(AMappingStrategy: ICacheMappingStrategy;
AStrategy: IdormPersistStrategy): ICustomCriteria;

### **TFrom Class** {#tfrom-class .unnumbered}

### TFrom Class {#tfrom-class-1 .unnumbered}

[\[dorm.Query.TFrom\]]{#dorm.Query.TFrom label="dorm.Query.TFrom"}

#### **Hierarchy** {#hierarchy-92 .unnumbered}

TFrom $>$ TInterfacedObject

#### **Fields** {#fields-19 .unnumbered}

[\[dorm.Query.TFrom-FScope\]]{#dorm.Query.TFrom-FScope
label="dorm.Query.TFrom-FScope"}

protected FScope: TDictionary$<$string, TRttiType$>$;

#### **Methods** {#methods-77 .unnumbered}

##### Create {#create-35 .unnumbered}

[\[dorm.Query.TFrom-Create\]]{#dorm.Query.TFrom-Create
label="dorm.Query.TFrom-Create"}

public constructor Create(AObject: TClass; ASQLable: ISQLable; AScope:
TDictionary$<$string, TRttiType$>$);

##### Destroy {#destroy-21 .unnumbered}

[\[dorm.Query.TFrom-Destroy\]]{#dorm.Query.TFrom-Destroy
label="dorm.Query.TFrom-Destroy"}

public destructor Destroy; override;

##### ToSQL {#tosql-3 .unnumbered}

[\[dorm.Query.TFrom-ToSQL\]]{#dorm.Query.TFrom-ToSQL
label="dorm.Query.TFrom-ToSQL"}

public function ToSQL(AMappingStrategy: ICacheMappingStrategy;
AStrategy: IdormPersistStrategy): ICustomCriteria;

##### \_as {#as .unnumbered}

[\[dorm.Query.TFrom-\_as\]]{#dorm.Query.TFrom-_as
label="dorm.Query.TFrom-_as"}

public function \_as(AAlias: string): TFrom;

##### Where {#where .unnumbered}

[\[dorm.Query.TFrom-Where\]]{#dorm.Query.TFrom-Where
label="dorm.Query.TFrom-Where"}

public function Where(AWhere: string): TFrom; overload;

##### Where {#where-1 .unnumbered}

[\[dorm.Query.TFrom-Where\]]{#dorm.Query.TFrom-Where
label="dorm.Query.TFrom-Where"}

public function Where(AWhere: string; AParams: array of const): TFrom;
overload;

##### groupBy {#groupby .unnumbered}

[\[dorm.Query.TFrom-groupBy\]]{#dorm.Query.TFrom-groupBy
label="dorm.Query.TFrom-groupBy"}

public function groupBy(AGroupBy: string): TFrom;

##### having {#having .unnumbered}

[\[dorm.Query.TFrom-having\]]{#dorm.Query.TFrom-having
label="dorm.Query.TFrom-having"}

public function having(AHaving: string): TFrom;

##### limit {#limit .unnumbered}

[\[dorm.Query.TFrom-limit\]]{#dorm.Query.TFrom-limit
label="dorm.Query.TFrom-limit"}

public function limit(ALimit: Integer): TFrom;

##### orderBy {#orderby .unnumbered}

[\[dorm.Query.TFrom-orderBy\]]{#dorm.Query.TFrom-orderBy
label="dorm.Query.TFrom-orderBy"}

public function orderBy(AOrderBy: string): TFrom;

### **TDSQLParser Class sealed** {#tdsqlparser-class-sealed .unnumbered}

### TDSQLParser Class sealed {#tdsqlparser-class-sealed-1 .unnumbered}

[\[dorm.Query.TDSQLParser\]]{#dorm.Query.TDSQLParser
label="dorm.Query.TDSQLParser"}

#### **Hierarchy** {#hierarchy-93 .unnumbered}

TDSQLParser $>$ TObject

#### **Methods** {#methods-78 .unnumbered}

##### GetColumnByField {#getcolumnbyfield .unnumbered}

[\[dorm.Query.TDSQLParser-GetColumnByField\]]{#dorm.Query.TDSQLParser-GetColumnByField
label="dorm.Query.TDSQLParser-GetColumnByField"}

public class function GetColumnByField(AClassName, AAttributeName:
string; AScope: TDictionary$<$string, TRttiType$>$; AMapping:
ICacheMappingStrategy; AStrategy: IdormPersistStrategy): string;

##### GetValueOf {#getvalueof .unnumbered}

[\[dorm.Query.TDSQLParser-GetValueOf\]]{#dorm.Query.TDSQLParser-GetValueOf
label="dorm.Query.TDSQLParser-GetValueOf"}

public class function GetValueOf(AMapping: ICacheMappingStrategy;
AStrategy: IdormPersistStrategy; AArguments:
TObjectList$<$TdormParameter$>$; AIndex: Integer): string;

##### Parse {#parse .unnumbered}

[\[dorm.Query.TDSQLParser-Parse\]]{#dorm.Query.TDSQLParser-Parse
label="dorm.Query.TDSQLParser-Parse"}

public class function Parse(ASQLWithParams: string; AMapping:
ICacheMappingStrategy; AStrategy: IdormPersistStrategy; AScope:
TDictionary$<$string, TRttiType$>$; AArguments:
TObjectList$<$TdormParameter$>$): string;

### **TSQLCustomCriteria Class** {#tsqlcustomcriteria-class .unnumbered}

### TSQLCustomCriteria Class {#tsqlcustomcriteria-class-1 .unnumbered}

[\[dorm.Query.TSQLCustomCriteria\]]{#dorm.Query.TSQLCustomCriteria
label="dorm.Query.TSQLCustomCriteria"}

#### **Hierarchy** {#hierarchy-94 .unnumbered}

TSQLCustomCriteria $>$

TdormCriteria

([\[dorm.Filters.TdormCriteria\]](#dorm.Filters.TdormCriteria){reference-type="ref"
reference="dorm.Filters.TdormCriteria"}) $>$ TInterfacedObject

#### **Methods** {#methods-79 .unnumbered}

##### Create {#create-36 .unnumbered}

[\[dorm.Query.TSQLCustomCriteria-Create\]]{#dorm.Query.TSQLCustomCriteria-Create
label="dorm.Query.TSQLCustomCriteria-Create"}

public constructor Create(ASQL: string);

##### GetItemClassInfo {#getitemclassinfo-4 .unnumbered}

[\[dorm.Query.TSQLCustomCriteria-GetItemClassInfo\]]{#dorm.Query.TSQLCustomCriteria-GetItemClassInfo
label="dorm.Query.TSQLCustomCriteria-GetItemClassInfo"}

public function GetItemClassInfo: PTypeInfo;

##### GetSQL {#getsql-5 .unnumbered}

[\[dorm.Query.TSQLCustomCriteria-GetSQL\]]{#dorm.Query.TSQLCustomCriteria-GetSQL
label="dorm.Query.TSQLCustomCriteria-GetSQL"}

public function GetSQL: string;

Functions and Procedures
------------------------

### **Select** {#select .unnumbered}

### Select {#select-1 .unnumbered}

[\[dorm.Query-Select\]]{#dorm.Query-Select label="dorm.Query-Select"}

function Select(): TSelect;

Types
-----

### **TdormParameterType** {#tdormparametertype .unnumbered}

### TdormParameterType {#tdormparametertype-1 .unnumbered}

[\[dorm.Query-TdormParameterType\]]{#dorm.Query-TdormParameterType
label="dorm.Query-TdormParameterType"}

TdormParameterType = (\...);

`TypeString`

:   [\[dorm.Query-TypeString\]]{#dorm.Query-TypeString
    label="dorm.Query-TypeString"}

`TypeInteger`

:   [\[dorm.Query-TypeInteger\]]{#dorm.Query-TypeInteger
    label="dorm.Query-TypeInteger"}

`TypeFloat`

:   [\[dorm.Query-TypeFloat\]]{#dorm.Query-TypeFloat
    label="dorm.Query-TypeFloat"}

`TypeBoolean`

:   [\[dorm.Query-TypeBoolean\]]{#dorm.Query-TypeBoolean
    label="dorm.Query-TypeBoolean"}

`TypeDate`

:   [\[dorm.Query-TypeDate\]]{#dorm.Query-TypeDate
    label="dorm.Query-TypeDate"}

`TypeDataTime`

:   [\[dorm.Query-TypeDataTime\]]{#dorm.Query-TypeDataTime
    label="dorm.Query-TypeDataTime"}

`TypeDecimal`

:   [\[dorm.Query-TypeDecimal\]]{#dorm.Query-TypeDecimal
    label="dorm.Query-TypeDecimal"}

Unit dorm.UOW {#dorm.UOW}
=============

Description
-----------

\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*
Copyright 2010-2015 Daniele Teti

Licensed under the Apache License, Version 2.0 (the \"License\"); you
may not use this file except in compliance with the License. You may
obtain a copy of the License at

<http://www.apache.org/licenses/LICENSE-2.0>

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an \"AS IS\" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.
\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*

Overview
--------

\[\\texttt{\\begin{ttfamily}TdormUOW\\end{ttfamily} Class}\]

:   

Classes, Interfaces, Objects and Records
----------------------------------------

### **TdormUOW Class** {#tdormuow-class .unnumbered}

### TdormUOW Class {#tdormuow-class-1 .unnumbered}

[\[dorm.UOW.TdormUOW\]]{#dorm.UOW.TdormUOW label="dorm.UOW.TdormUOW"}

#### **Hierarchy** {#hierarchy-95 .unnumbered}

TdormUOW $>$ TObject

#### **Fields** {#fields-20 .unnumbered}

[\[dorm.UOW.TdormUOW-FUOWInsert\]]{#dorm.UOW.TdormUOW-FUOWInsert
label="dorm.UOW.TdormUOW-FUOWInsert"}

protected FUOWInsert: TObjectList$<$TObject$>$;

[\[dorm.UOW.TdormUOW-FUOWUpdate\]]{#dorm.UOW.TdormUOW-FUOWUpdate
label="dorm.UOW.TdormUOW-FUOWUpdate"}

protected FUOWUpdate: TObjectList$<$TObject$>$;

[\[dorm.UOW.TdormUOW-FUOWDelete\]]{#dorm.UOW.TdormUOW-FUOWDelete
label="dorm.UOW.TdormUOW-FUOWDelete"}

protected FUOWDelete: TObjectList$<$TObject$>$;

#### **Methods** {#methods-80 .unnumbered}

##### Create {#create-37 .unnumbered}

[\[dorm.UOW.TdormUOW-Create\]]{#dorm.UOW.TdormUOW-Create
label="dorm.UOW.TdormUOW-Create"}

public constructor Create; virtual;

##### Destroy {#destroy-22 .unnumbered}

[\[dorm.UOW.TdormUOW-Destroy\]]{#dorm.UOW.TdormUOW-Destroy
label="dorm.UOW.TdormUOW-Destroy"}

public destructor Destroy; override;

##### AddInsertOrUpdate {#addinsertorupdate .unnumbered}

[\[dorm.UOW.TdormUOW-AddInsertOrUpdate\]]{#dorm.UOW.TdormUOW-AddInsertOrUpdate
label="dorm.UOW.TdormUOW-AddInsertOrUpdate"}

public function AddInsertOrUpdate(Obj: TObject; const OIDPropertyName:
string = 'ID'): TdormUOW;

##### AddDelete {#adddelete .unnumbered}

[\[dorm.UOW.TdormUOW-AddDelete\]]{#dorm.UOW.TdormUOW-AddDelete
label="dorm.UOW.TdormUOW-AddDelete"}

public function AddDelete(Obj: TObject): TdormUOW;

##### AddInsert {#addinsert .unnumbered}

[\[dorm.UOW.TdormUOW-AddInsert\]]{#dorm.UOW.TdormUOW-AddInsert
label="dorm.UOW.TdormUOW-AddInsert"}

public function AddInsert(Obj: TObject): TdormUOW;

##### AddUpdate {#addupdate .unnumbered}

[\[dorm.UOW.TdormUOW-AddUpdate\]]{#dorm.UOW.TdormUOW-AddUpdate
label="dorm.UOW.TdormUOW-AddUpdate"}

public function AddUpdate(Obj: TObject): TdormUOW;

##### GetUOWInsert {#getuowinsert .unnumbered}

[\[dorm.UOW.TdormUOW-GetUOWInsert\]]{#dorm.UOW.TdormUOW-GetUOWInsert
label="dorm.UOW.TdormUOW-GetUOWInsert"}

public function GetUOWInsert: TObjectList$<$TObject$>$;

##### GetUOWUpdate {#getuowupdate .unnumbered}

[\[dorm.UOW.TdormUOW-GetUOWUpdate\]]{#dorm.UOW.TdormUOW-GetUOWUpdate
label="dorm.UOW.TdormUOW-GetUOWUpdate"}

public function GetUOWUpdate: TObjectList$<$TObject$>$;

##### GetUOWDelete {#getuowdelete .unnumbered}

[\[dorm.UOW.TdormUOW-GetUOWDelete\]]{#dorm.UOW.TdormUOW-GetUOWDelete
label="dorm.UOW.TdormUOW-GetUOWDelete"}

public function GetUOWDelete: TObjectList$<$TObject$>$;

##### Clear {#clear-6 .unnumbered}

[\[dorm.UOW.TdormUOW-Clear\]]{#dorm.UOW.TdormUOW-Clear
label="dorm.UOW.TdormUOW-Clear"}

public procedure Clear;

##### FreeDeleted {#freedeleted .unnumbered}

[\[dorm.UOW.TdormUOW-FreeDeleted\]]{#dorm.UOW.TdormUOW-FreeDeleted
label="dorm.UOW.TdormUOW-FreeDeleted"}

public procedure FreeDeleted;

Unit dorm.Utils {#dorm.Utils}
===============

Description
-----------

\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*
Copyright 2010-2015 Daniele Teti

Licensed under the Apache License, Version 2.0 (the \"License\"); you
may not use this file except in compliance with the License. You may
obtain a copy of the License at

<http://www.apache.org/licenses/LICENSE-2.0>

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an \"AS IS\" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.
\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*

Overview
--------

\[\\texttt{\\begin{ttfamily}TdormUtils\\end{ttfamily} Class}\]

:   

```{=html}
<!-- -->
```

`FieldFor`

:   

Classes, Interfaces, Objects and Records
----------------------------------------

### **TdormUtils Class sealed** {#tdormutils-class-sealed .unnumbered}

### TdormUtils Class sealed {#tdormutils-class-sealed-1 .unnumbered}

[\[dorm.Utils.TdormUtils\]]{#dorm.Utils.TdormUtils
label="dorm.Utils.TdormUtils"}

#### **Hierarchy** {#hierarchy-96 .unnumbered}

TdormUtils $>$ TObject

#### **Fields** {#fields-21 .unnumbered}

[\[dorm.Utils.TdormUtils-ctx\]]{#dorm.Utils.TdormUtils-ctx
label="dorm.Utils.TdormUtils-ctx"}

public class var ctx: TRttiContext;

#### **Methods** {#methods-81 .unnumbered}

##### MethodCall {#methodcall .unnumbered}

[\[dorm.Utils.TdormUtils-MethodCall\]]{#dorm.Utils.TdormUtils-MethodCall
label="dorm.Utils.TdormUtils-MethodCall"}

public class function MethodCall(AObject: TObject; AMethodName: string;
AParameters: array of TValue): TValue;

##### SetProperty {#setproperty .unnumbered}

[\[dorm.Utils.TdormUtils-SetProperty\]]{#dorm.Utils.TdormUtils-SetProperty
label="dorm.Utils.TdormUtils-SetProperty"}

public class procedure SetProperty(Obj: TObject; const PropertyName:
string; const Value: TValue); overload; static;

##### SetProperty {#setproperty-1 .unnumbered}

[\[dorm.Utils.TdormUtils-SetProperty\]]{#dorm.Utils.TdormUtils-SetProperty
label="dorm.Utils.TdormUtils-SetProperty"}

public class procedure SetProperty(Obj: TObject; const MappingCache:
TMappingCache; const Value: TValue); overload; static;

##### GetFieldType {#getfieldtype .unnumbered}

[\[dorm.Utils.TdormUtils-GetFieldType\]]{#dorm.Utils.TdormUtils-GetFieldType
label="dorm.Utils.TdormUtils-GetFieldType"}

public class function GetFieldType(AProp: TRttiProperty): string;

##### ObjectToDataSet {#objecttodataset .unnumbered}

[\[dorm.Utils.TdormUtils-ObjectToDataSet\]]{#dorm.Utils.TdormUtils-ObjectToDataSet
label="dorm.Utils.TdormUtils-ObjectToDataSet"}

public class procedure ObjectToDataSet(Obj: TObject; Field: TField; var
Value: Variant);

##### DatasetToObject {#datasettoobject .unnumbered}

[\[dorm.Utils.TdormUtils-DatasetToObject\]]{#dorm.Utils.TdormUtils-DatasetToObject
label="dorm.Utils.TdormUtils-DatasetToObject"}

public class procedure DatasetToObject(Dataset: TDataset; Obj: TObject);

##### GetProperty {#getproperty .unnumbered}

[\[dorm.Utils.TdormUtils-GetProperty\]]{#dorm.Utils.TdormUtils-GetProperty
label="dorm.Utils.TdormUtils-GetProperty"}

public class function GetProperty(Obj: TObject; const PropertyName:
string): TValue;

##### GetField {#getfield .unnumbered}

[\[dorm.Utils.TdormUtils-GetField\]]{#dorm.Utils.TdormUtils-GetField
label="dorm.Utils.TdormUtils-GetField"}

public class function GetField(Obj: TObject; const PropertyName: string)
: TValue; overload;

##### GetField {#getfield-1 .unnumbered}

[\[dorm.Utils.TdormUtils-GetField\]]{#dorm.Utils.TdormUtils-GetField
label="dorm.Utils.TdormUtils-GetField"}

public class function GetField(Obj: TObject; const MappingCache:
TMappingCache) : TValue; overload;

##### SetField {#setfield .unnumbered}

[\[dorm.Utils.TdormUtils-SetField\]]{#dorm.Utils.TdormUtils-SetField
label="dorm.Utils.TdormUtils-SetField"}

public class procedure SetField(Obj: TObject; const PropertyName:
string; const Value: TValue); overload;

##### SetField {#setfield-1 .unnumbered}

[\[dorm.Utils.TdormUtils-SetField\]]{#dorm.Utils.TdormUtils-SetField
label="dorm.Utils.TdormUtils-SetField"}

public class procedure SetField(Obj: TObject; const MappingCache:
TMappingCache; const Value: TValue); overload;

##### Clone {#clone-1 .unnumbered}

[\[dorm.Utils.TdormUtils-Clone\]]{#dorm.Utils.TdormUtils-Clone
label="dorm.Utils.TdormUtils-Clone"}

public class function Clone(Obj: TObject): TObject; static;

##### CopyObject {#copyobject-2 .unnumbered}

[\[dorm.Utils.TdormUtils-CopyObject\]]{#dorm.Utils.TdormUtils-CopyObject
label="dorm.Utils.TdormUtils-CopyObject"}

public class procedure CopyObject(SourceObj, TargetObj: TObject);
static;

##### CreateObject {#createobject .unnumbered}

[\[dorm.Utils.TdormUtils-CreateObject\]]{#dorm.Utils.TdormUtils-CreateObject
label="dorm.Utils.TdormUtils-CreateObject"}

public class function CreateObject(ARttiType: TRttiType): TObject;
static;

##### GetAttribute {#getattribute-3 .unnumbered}

[\[dorm.Utils.TdormUtils-GetAttribute\]]{#dorm.Utils.TdormUtils-GetAttribute
label="dorm.Utils.TdormUtils-GetAttribute"}

public class function GetAttribute$<$T: TCustomAttribute$>$(const Obj:
TRttiObject) : T; overload;

##### GetAttribute {#getattribute-4 .unnumbered}

[\[dorm.Utils.TdormUtils-GetAttribute\]]{#dorm.Utils.TdormUtils-GetAttribute
label="dorm.Utils.TdormUtils-GetAttribute"}

public class function GetAttribute$<$T: TCustomAttribute$>$(const Obj:
TRttiType) : T; overload;

##### HasAttribute {#hasattribute .unnumbered}

[\[dorm.Utils.TdormUtils-HasAttribute\]]{#dorm.Utils.TdormUtils-HasAttribute
label="dorm.Utils.TdormUtils-HasAttribute"}

public class function HasAttribute$<$T: TCustomAttribute$>$ (const Obj:
TRttiObject): Boolean;

##### EqualValues {#equalvalues .unnumbered}

[\[dorm.Utils.TdormUtils-EqualValues\]]{#dorm.Utils.TdormUtils-EqualValues
label="dorm.Utils.TdormUtils-EqualValues"}

public class function EqualValues(source, destination: TValue): Boolean;

Functions and Procedures
------------------------

### **FieldFor** {#fieldfor .unnumbered}

### FieldFor {#fieldfor-1 .unnumbered}

[\[dorm.Utils-FieldFor\]]{#dorm.Utils-FieldFor
label="dorm.Utils-FieldFor"}

function FieldFor(const PropertyName: string): string; inline;

Unit dorm.utils.Sequences {#dorm.utils.Sequences}
=========================

Description
-----------

\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*
Copyright 2010-2015 Daniele Teti

Licensed under the Apache License, Version 2.0 (the \"License\"); you
may not use this file except in compliance with the License. You may
obtain a copy of the License at

<http://www.apache.org/licenses/LICENSE-2.0>

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an \"AS IS\" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.
\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*

Overview
--------

\[\\texttt{\\begin{ttfamily}TSequenceGUID\\end{ttfamily} Class}\]

:   

Classes, Interfaces, Objects and Records
----------------------------------------

### **TSequenceGUID Class** {#tsequenceguid-class .unnumbered}

### TSequenceGUID Class {#tsequenceguid-class-1 .unnumbered}

[\[dorm.utils.Sequences.TSequenceGUID\]]{#dorm.utils.Sequences.TSequenceGUID
label="dorm.utils.Sequences.TSequenceGUID"}

#### **Hierarchy** {#hierarchy-97 .unnumbered}

TSequenceGUID $>$ TObject

#### **Methods** {#methods-82 .unnumbered}

##### NewGUID {#newguid .unnumbered}

[\[dorm.utils.Sequences.TSequenceGUID-NewGUID\]]{#dorm.utils.Sequences.TSequenceGUID-NewGUID
label="dorm.utils.Sequences.TSequenceGUID-NewGUID"}

public class function NewGUID: string;

Unit superdate {#superdate}
==============

Overview
--------

`JavaToDelphiDateTime`

:   

`DelphiToJavaDateTime`

:   

`DelphiDateTimeToISO8601Date`

:   

`ISO8601DateToJavaDateTime`

:   

`ISO8601DateToDelphiDateTime`

:   

Functions and Procedures
------------------------

### **JavaToDelphiDateTime** {#javatodelphidatetime .unnumbered}

### JavaToDelphiDateTime {#javatodelphidatetime-1 .unnumbered}

[\[superdate-JavaToDelphiDateTime\]]{#superdate-JavaToDelphiDateTime
label="superdate-JavaToDelphiDateTime"}

function JavaToDelphiDateTime(const dt: Int64): TDateTime;

### **DelphiToJavaDateTime** {#delphitojavadatetime .unnumbered}

### DelphiToJavaDateTime {#delphitojavadatetime-1 .unnumbered}

[\[superdate-DelphiToJavaDateTime\]]{#superdate-DelphiToJavaDateTime
label="superdate-DelphiToJavaDateTime"}

function DelphiToJavaDateTime(const dt: TDateTime): Int64;

### **DelphiDateTimeToISO8601Date** {#delphidatetimetoiso8601date .unnumbered}

### DelphiDateTimeToISO8601Date {#delphidatetimetoiso8601date-1 .unnumbered}

[\[superdate-DelphiDateTimeToISO8601Date\]]{#superdate-DelphiDateTimeToISO8601Date
label="superdate-DelphiDateTimeToISO8601Date"}

function DelphiDateTimeToISO8601Date(dt: TDateTime): SOString;

### **ISO8601DateToJavaDateTime** {#iso8601datetojavadatetime .unnumbered}

### ISO8601DateToJavaDateTime {#iso8601datetojavadatetime-1 .unnumbered}

[\[superdate-ISO8601DateToJavaDateTime\]]{#superdate-ISO8601DateToJavaDateTime
label="superdate-ISO8601DateToJavaDateTime"}

function ISO8601DateToJavaDateTime(const str: SOString; var ms: Int64):
Boolean;

### **ISO8601DateToDelphiDateTime** {#iso8601datetodelphidatetime .unnumbered}

### ISO8601DateToDelphiDateTime {#iso8601datetodelphidatetime-1 .unnumbered}

[\[superdate-ISO8601DateToDelphiDateTime\]]{#superdate-ISO8601DateToDelphiDateTime
label="superdate-ISO8601DateToDelphiDateTime"}

function ISO8601DateToDelphiDateTime(const str: SOString; var dt:
TDateTime): Boolean;

Unit superobject {#superobject}
================

Description
-----------

track memory leack daniele teti.. starting from DelphiXE7

Overview
--------

\[\\texttt{\\begin{ttfamily}TSuperAvlEntry\\end{ttfamily} Class}\]

:   

\[\\texttt{\\begin{ttfamily}TSuperAvlTree\\end{ttfamily} Class}\]

:   

\[\\texttt{\\begin{ttfamily}TSuperTableString\\end{ttfamily} Class}\]

:   

\[\\texttt{\\begin{ttfamily}TSuperAvlIterator\\end{ttfamily} Class}\]

:   

\[\\texttt{\\begin{ttfamily}TSuperArray\\end{ttfamily} Class}\]

:   

\[\\texttt{\\begin{ttfamily}TSuperWriter\\end{ttfamily} Class}\]

:   

\[\\texttt{\\begin{ttfamily}TSuperWriterString\\end{ttfamily} Class}\]

:   

\[\\texttt{\\begin{ttfamily}TSuperWriterStream\\end{ttfamily} Class}\]

:   

\[\\texttt{\\begin{ttfamily}TSuperAnsiWriterStream\\end{ttfamily} Class}\]

:   

\[\\texttt{\\begin{ttfamily}TSuperUnicodeWriterStream\\end{ttfamily} Class}\]

:   

\[\\texttt{\\begin{ttfamily}TSuperWriterFake\\end{ttfamily} Class}\]

:   

\[\\texttt{\\begin{ttfamily}TSuperWriterSock\\end{ttfamily} Class}\]

:   

\[\\texttt{\\begin{ttfamily}TSuperTokenerSrec\\end{ttfamily} Record}\]

:   

\[\\texttt{\\begin{ttfamily}TSuperTokenizer\\end{ttfamily} Class}\]

:   

\[\\texttt{\\begin{ttfamily}TSuperEnumerator\\end{ttfamily} Class}\]

:   

\[\\texttt{\\begin{ttfamily}ISuperObject\\end{ttfamily} Interface}\]

:   

\[\\texttt{\\begin{ttfamily}TSuperObject\\end{ttfamily} Class}\]

:   

\[\\texttt{\\begin{ttfamily}TSuperAttribute\\end{ttfamily} Class}\]

:   

\[\\texttt{\\begin{ttfamily}SOName\\end{ttfamily} Class}\]

:   

\[\\texttt{\\begin{ttfamily}SODefault\\end{ttfamily} Class}\]

:   

\[\\texttt{\\begin{ttfamily}TSuperRttiContext\\end{ttfamily} Class}\]

:   

\[\\texttt{\\begin{ttfamily}TSuperObjectHelper\\end{ttfamily} Class}\]

:   

\[\\texttt{\\begin{ttfamily}TSuperObjectIter\\end{ttfamily} Record}\]

:   

```{=html}
<!-- -->
```

`ObjectIsError`

:   

`ObjectIsType`

:   

`ObjectGetType`

:   

`ObjectIsNull`

:   

`ObjectFindFirst`

:   

`ObjectFindNext`

:   

`ObjectFindClose`

:   

`SO`

:   

`SO`

:   

`SO`

:   

`SA`

:   

`TryObjectToDate`

:   

`UUIDToString`

:   

`StringToUUID`

:   

`TrySOInvoke`

:   

`SOInvoke`

:   

`SOInvoke`

:   

Classes, Interfaces, Objects and Records
----------------------------------------

### **TSuperAvlEntry Class** {#tsuperavlentry-class .unnumbered}

### TSuperAvlEntry Class {#tsuperavlentry-class-1 .unnumbered}

[\[superobject.TSuperAvlEntry\]]{#superobject.TSuperAvlEntry
label="superobject.TSuperAvlEntry"}

#### **Hierarchy** {#hierarchy-98 .unnumbered}

TSuperAvlEntry $>$ TObject

#### **Properties** {#properties-21 .unnumbered}

[\[superobject.TSuperAvlEntry-Name\]]{#superobject.TSuperAvlEntry-Name
label="superobject.TSuperAvlEntry-Name"}

public property Name: SOString read FName;

[\[superobject.TSuperAvlEntry-Ptr\]]{#superobject.TSuperAvlEntry-Ptr
label="superobject.TSuperAvlEntry-Ptr"}

public property Ptr: Pointer read FPtr;

[\[superobject.TSuperAvlEntry-Value\]]{#superobject.TSuperAvlEntry-Value
label="superobject.TSuperAvlEntry-Value"}

public property Value: ISuperObject read GetValue write SetValue;

#### **Methods** {#methods-83 .unnumbered}

##### Hash {#hash .unnumbered}

[\[superobject.TSuperAvlEntry-Hash\]]{#superobject.TSuperAvlEntry-Hash
label="superobject.TSuperAvlEntry-Hash"}

public class function Hash(const k: SOString): Cardinal; virtual;

##### Create {#create-38 .unnumbered}

[\[superobject.TSuperAvlEntry-Create\]]{#superobject.TSuperAvlEntry-Create
label="superobject.TSuperAvlEntry-Create"}

public constructor Create(const AName: SOString; Obj: Pointer); virtual;

### **TSuperAvlTree Class** {#tsuperavltree-class .unnumbered}

### TSuperAvlTree Class {#tsuperavltree-class-1 .unnumbered}

[\[superobject.TSuperAvlTree\]]{#superobject.TSuperAvlTree
label="superobject.TSuperAvlTree"}

#### **Hierarchy** {#hierarchy-99 .unnumbered}

TSuperAvlTree $>$ TObject

#### **Properties** {#properties-22 .unnumbered}

[\[superobject.TSuperAvlTree-count\]]{#superobject.TSuperAvlTree-count
label="superobject.TSuperAvlTree-count"}

public property count: Integer read FCount;

#### **Methods** {#methods-84 .unnumbered}

##### doDeleteEntry {#dodeleteentry .unnumbered}

[\[superobject.TSuperAvlTree-doDeleteEntry\]]{#superobject.TSuperAvlTree-doDeleteEntry
label="superobject.TSuperAvlTree-doDeleteEntry"}

protected procedure doDeleteEntry(Entry: TSuperAvlEntry; all: boolean);
virtual;

##### CompareNodeNode {#comparenodenode .unnumbered}

[\[superobject.TSuperAvlTree-CompareNodeNode\]]{#superobject.TSuperAvlTree-CompareNodeNode
label="superobject.TSuperAvlTree-CompareNodeNode"}

protected function CompareNodeNode(node1, node2: TSuperAvlEntry):
integer; virtual;

##### CompareKeyNode {#comparekeynode .unnumbered}

[\[superobject.TSuperAvlTree-CompareKeyNode\]]{#superobject.TSuperAvlTree-CompareKeyNode
label="superobject.TSuperAvlTree-CompareKeyNode"}

protected function CompareKeyNode(const k: SOString; h: TSuperAvlEntry):
integer; virtual;

##### Insert {#insert-6 .unnumbered}

[\[superobject.TSuperAvlTree-Insert\]]{#superobject.TSuperAvlTree-Insert
label="superobject.TSuperAvlTree-Insert"}

protected function Insert(h: TSuperAvlEntry): TSuperAvlEntry; virtual;

##### Search {#search .unnumbered}

[\[superobject.TSuperAvlTree-Search\]]{#superobject.TSuperAvlTree-Search
label="superobject.TSuperAvlTree-Search"}

protected function Search(const k: SOString; st: TSuperAvlSearchTypes =
\[stEqual\]): TSuperAvlEntry; virtual;

##### Create {#create-39 .unnumbered}

[\[superobject.TSuperAvlTree-Create\]]{#superobject.TSuperAvlTree-Create
label="superobject.TSuperAvlTree-Create"}

public constructor Create; virtual;

##### Destroy {#destroy-23 .unnumbered}

[\[superobject.TSuperAvlTree-Destroy\]]{#superobject.TSuperAvlTree-Destroy
label="superobject.TSuperAvlTree-Destroy"}

public destructor Destroy; override;

##### IsEmpty {#isempty .unnumbered}

[\[superobject.TSuperAvlTree-IsEmpty\]]{#superobject.TSuperAvlTree-IsEmpty
label="superobject.TSuperAvlTree-IsEmpty"}

public function IsEmpty: boolean;

##### Clear {#clear-7 .unnumbered}

[\[superobject.TSuperAvlTree-Clear\]]{#superobject.TSuperAvlTree-Clear
label="superobject.TSuperAvlTree-Clear"}

public procedure Clear(all: boolean = false); virtual;

##### Pack {#pack .unnumbered}

[\[superobject.TSuperAvlTree-Pack\]]{#superobject.TSuperAvlTree-Pack
label="superobject.TSuperAvlTree-Pack"}

public procedure Pack(all: boolean);

##### Delete {#delete-6 .unnumbered}

[\[superobject.TSuperAvlTree-Delete\]]{#superobject.TSuperAvlTree-Delete
label="superobject.TSuperAvlTree-Delete"}

public function Delete(const k: SOString): ISuperObject;

##### GetEnumerator {#getenumerator-2 .unnumbered}

[\[superobject.TSuperAvlTree-GetEnumerator\]]{#superobject.TSuperAvlTree-GetEnumerator
label="superobject.TSuperAvlTree-GetEnumerator"}

public function GetEnumerator: TSuperAvlIterator;

### **TSuperTableString Class** {#tsupertablestring-class .unnumbered}

### TSuperTableString Class {#tsupertablestring-class-1 .unnumbered}

[\[superobject.TSuperTableString\]]{#superobject.TSuperTableString
label="superobject.TSuperTableString"}

#### **Hierarchy** {#hierarchy-100 .unnumbered}

TSuperTableString $>$

TSuperAvlTree

([\[superobject.TSuperAvlTree\]](#superobject.TSuperAvlTree){reference-type="ref"
reference="superobject.TSuperAvlTree"}) $>$ TObject

#### **Properties** {#properties-23 .unnumbered}

[\[superobject.TSuperTableString-O\]]{#superobject.TSuperTableString-O
label="superobject.TSuperTableString-O"}

public property O\[constk:SOString\]: ISuperObject read GetO write PutO;

[\[superobject.TSuperTableString-S\]]{#superobject.TSuperTableString-S
label="superobject.TSuperTableString-S"}

public property S\[constk:SOString\]: SOString read GetS write PutS;

[\[superobject.TSuperTableString-I\]]{#superobject.TSuperTableString-I
label="superobject.TSuperTableString-I"}

public property I\[constk:SOString\]: SuperInt read GetI write PutI;

[\[superobject.TSuperTableString-D\]]{#superobject.TSuperTableString-D
label="superobject.TSuperTableString-D"}

public property D\[constk:SOString\]: Double read GetD write PutD;

[\[superobject.TSuperTableString-B\]]{#superobject.TSuperTableString-B
label="superobject.TSuperTableString-B"}

public property B\[constk:SOString\]: Boolean read GetB write PutB;

[\[superobject.TSuperTableString-M\]]{#superobject.TSuperTableString-M
label="superobject.TSuperTableString-M"}

public property M\[constk:SOString\]: TSuperMethod read GetM write PutM;

[\[superobject.TSuperTableString-N\]]{#superobject.TSuperTableString-N
label="superobject.TSuperTableString-N"}

public property N\[constk:SOString\]: ISuperObject read GetN write PutN;

[\[superobject.TSuperTableString-C\]]{#superobject.TSuperTableString-C
label="superobject.TSuperTableString-C"}

public property C\[constk:SOString\]: Currency read GetC write PutC;

#### **Methods** {#methods-85 .unnumbered}

##### doDeleteEntry {#dodeleteentry-1 .unnumbered}

[\[superobject.TSuperTableString-doDeleteEntry\]]{#superobject.TSuperTableString-doDeleteEntry
label="superobject.TSuperTableString-doDeleteEntry"}

protected procedure doDeleteEntry(Entry: TSuperAvlEntry; all: boolean);
override;

##### PutO {#puto .unnumbered}

[\[superobject.TSuperTableString-PutO\]]{#superobject.TSuperTableString-PutO
label="superobject.TSuperTableString-PutO"}

protected procedure PutO(const k: SOString; const value: ISuperObject);

##### GetO {#geto .unnumbered}

[\[superobject.TSuperTableString-GetO\]]{#superobject.TSuperTableString-GetO
label="superobject.TSuperTableString-GetO"}

protected function GetO(const k: SOString): ISuperObject;

##### PutS {#puts .unnumbered}

[\[superobject.TSuperTableString-PutS\]]{#superobject.TSuperTableString-PutS
label="superobject.TSuperTableString-PutS"}

protected procedure PutS(const k: SOString; const value: SOString);

##### GetS {#gets .unnumbered}

[\[superobject.TSuperTableString-GetS\]]{#superobject.TSuperTableString-GetS
label="superobject.TSuperTableString-GetS"}

protected function GetS(const k: SOString): SOString;

##### PutI {#puti .unnumbered}

[\[superobject.TSuperTableString-PutI\]]{#superobject.TSuperTableString-PutI
label="superobject.TSuperTableString-PutI"}

protected procedure PutI(const k: SOString; value: SuperInt);

##### GetI {#geti .unnumbered}

[\[superobject.TSuperTableString-GetI\]]{#superobject.TSuperTableString-GetI
label="superobject.TSuperTableString-GetI"}

protected function GetI(const k: SOString): SuperInt;

##### PutD {#putd .unnumbered}

[\[superobject.TSuperTableString-PutD\]]{#superobject.TSuperTableString-PutD
label="superobject.TSuperTableString-PutD"}

protected procedure PutD(const k: SOString; value: Double);

##### GetD {#getd .unnumbered}

[\[superobject.TSuperTableString-GetD\]]{#superobject.TSuperTableString-GetD
label="superobject.TSuperTableString-GetD"}

protected function GetD(const k: SOString): Double;

##### PutB {#putb .unnumbered}

[\[superobject.TSuperTableString-PutB\]]{#superobject.TSuperTableString-PutB
label="superobject.TSuperTableString-PutB"}

protected procedure PutB(const k: SOString; value: Boolean);

##### GetB {#getb .unnumbered}

[\[superobject.TSuperTableString-GetB\]]{#superobject.TSuperTableString-GetB
label="superobject.TSuperTableString-GetB"}

protected function GetB(const k: SOString): Boolean;

##### PutM {#putm .unnumbered}

[\[superobject.TSuperTableString-PutM\]]{#superobject.TSuperTableString-PutM
label="superobject.TSuperTableString-PutM"}

protected procedure PutM(const k: SOString; value: TSuperMethod);

##### GetM {#getm .unnumbered}

[\[superobject.TSuperTableString-GetM\]]{#superobject.TSuperTableString-GetM
label="superobject.TSuperTableString-GetM"}

protected function GetM(const k: SOString): TSuperMethod;

##### PutN {#putn .unnumbered}

[\[superobject.TSuperTableString-PutN\]]{#superobject.TSuperTableString-PutN
label="superobject.TSuperTableString-PutN"}

protected procedure PutN(const k: SOString; const value: ISuperObject);

##### GetN {#getn .unnumbered}

[\[superobject.TSuperTableString-GetN\]]{#superobject.TSuperTableString-GetN
label="superobject.TSuperTableString-GetN"}

protected function GetN(const k: SOString): ISuperObject;

##### PutC {#putc .unnumbered}

[\[superobject.TSuperTableString-PutC\]]{#superobject.TSuperTableString-PutC
label="superobject.TSuperTableString-PutC"}

protected procedure PutC(const k: SOString; value: Currency);

##### GetC {#getc .unnumbered}

[\[superobject.TSuperTableString-GetC\]]{#superobject.TSuperTableString-GetC
label="superobject.TSuperTableString-GetC"}

protected function GetC(const k: SOString): Currency;

##### GetValues {#getvalues .unnumbered}

[\[superobject.TSuperTableString-GetValues\]]{#superobject.TSuperTableString-GetValues
label="superobject.TSuperTableString-GetValues"}

public function GetValues: ISuperObject;

##### GetNames {#getnames .unnumbered}

[\[superobject.TSuperTableString-GetNames\]]{#superobject.TSuperTableString-GetNames
label="superobject.TSuperTableString-GetNames"}

public function GetNames: ISuperObject;

##### Find {#find .unnumbered}

[\[superobject.TSuperTableString-Find\]]{#superobject.TSuperTableString-Find
label="superobject.TSuperTableString-Find"}

public function Find(const k: SOString; var value: ISuperObject):
Boolean;

##### Exists {#exists .unnumbered}

[\[superobject.TSuperTableString-Exists\]]{#superobject.TSuperTableString-Exists
label="superobject.TSuperTableString-Exists"}

public function Exists(const k: SOString): Boolean;

### **TSuperAvlIterator Class** {#tsuperavliterator-class .unnumbered}

### TSuperAvlIterator Class {#tsuperavliterator-class-1 .unnumbered}

[\[superobject.TSuperAvlIterator\]]{#superobject.TSuperAvlIterator
label="superobject.TSuperAvlIterator"}

#### **Hierarchy** {#hierarchy-101 .unnumbered}

TSuperAvlIterator $>$ TObject

#### **Properties** {#properties-24 .unnumbered}

[\[superobject.TSuperAvlIterator-Current\]]{#superobject.TSuperAvlIterator-Current
label="superobject.TSuperAvlIterator-Current"}

public property Current: TSuperAvlEntry read GetIter;

#### **Methods** {#methods-86 .unnumbered}

##### Create {#create-40 .unnumbered}

[\[superobject.TSuperAvlIterator-Create\]]{#superobject.TSuperAvlIterator-Create
label="superobject.TSuperAvlIterator-Create"}

public constructor Create(tree: TSuperAvlTree); virtual;

##### Search {#search-1 .unnumbered}

[\[superobject.TSuperAvlIterator-Search\]]{#superobject.TSuperAvlIterator-Search
label="superobject.TSuperAvlIterator-Search"}

public procedure Search(const k: SOString; st: TSuperAvlSearchTypes =
\[stEQual\]);

##### First {#first .unnumbered}

[\[superobject.TSuperAvlIterator-First\]]{#superobject.TSuperAvlIterator-First
label="superobject.TSuperAvlIterator-First"}

public procedure First;

##### Last {#last .unnumbered}

[\[superobject.TSuperAvlIterator-Last\]]{#superobject.TSuperAvlIterator-Last
label="superobject.TSuperAvlIterator-Last"}

public procedure Last;

##### GetIter {#getiter .unnumbered}

[\[superobject.TSuperAvlIterator-GetIter\]]{#superobject.TSuperAvlIterator-GetIter
label="superobject.TSuperAvlIterator-GetIter"}

public function GetIter: TSuperAvlEntry;

##### Next {#next .unnumbered}

[\[superobject.TSuperAvlIterator-Next\]]{#superobject.TSuperAvlIterator-Next
label="superobject.TSuperAvlIterator-Next"}

public procedure Next;

##### Prior {#prior .unnumbered}

[\[superobject.TSuperAvlIterator-Prior\]]{#superobject.TSuperAvlIterator-Prior
label="superobject.TSuperAvlIterator-Prior"}

public procedure Prior;

##### MoveNext {#movenext .unnumbered}

[\[superobject.TSuperAvlIterator-MoveNext\]]{#superobject.TSuperAvlIterator-MoveNext
label="superobject.TSuperAvlIterator-MoveNext"}

public function MoveNext: Boolean;

delphi enumerator

### **TSuperArray Class** {#tsuperarray-class .unnumbered}

### TSuperArray Class {#tsuperarray-class-1 .unnumbered}

[\[superobject.TSuperArray\]]{#superobject.TSuperArray
label="superobject.TSuperArray"}

#### **Hierarchy** {#hierarchy-102 .unnumbered}

TSuperArray $>$ TObject

#### **Properties** {#properties-25 .unnumbered}

[\[superobject.TSuperArray-Length\]]{#superobject.TSuperArray-Length
label="superobject.TSuperArray-Length"}

public property Length: Integer read FLength;

[\[superobject.TSuperArray-N\]]{#superobject.TSuperArray-N
label="superobject.TSuperArray-N"}

public property N\[constindex:integer\]: ISuperObject read GetN write
PutN;

[\[superobject.TSuperArray-O\]]{#superobject.TSuperArray-O
label="superobject.TSuperArray-O"}

public property O\[constindex:integer\]: ISuperObject read GetO write
PutO;

[\[superobject.TSuperArray-B\]]{#superobject.TSuperArray-B
label="superobject.TSuperArray-B"}

public property B\[constindex:integer\]: boolean read GetB write PutB;

[\[superobject.TSuperArray-I\]]{#superobject.TSuperArray-I
label="superobject.TSuperArray-I"}

public property I\[constindex:integer\]: SuperInt read GetI write PutI;

[\[superobject.TSuperArray-D\]]{#superobject.TSuperArray-D
label="superobject.TSuperArray-D"}

public property D\[constindex:integer\]: Double read GetD write PutD;

[\[superobject.TSuperArray-C\]]{#superobject.TSuperArray-C
label="superobject.TSuperArray-C"}

public property C\[constindex:integer\]: Currency read GetC write PutC;

[\[superobject.TSuperArray-S\]]{#superobject.TSuperArray-S
label="superobject.TSuperArray-S"}

public property S\[constindex:integer\]: SOString read GetS write PutS;

[\[superobject.TSuperArray-M\]]{#superobject.TSuperArray-M
label="superobject.TSuperArray-M"}

public property M\[constindex:integer\]: TSuperMethod read GetM write
PutM;

#### **Methods** {#methods-87 .unnumbered}

##### GetO {#geto-1 .unnumbered}

[\[superobject.TSuperArray-GetO\]]{#superobject.TSuperArray-GetO
label="superobject.TSuperArray-GetO"}

protected function GetO(const index: integer): ISuperObject;

##### PutO {#puto-1 .unnumbered}

[\[superobject.TSuperArray-PutO\]]{#superobject.TSuperArray-PutO
label="superobject.TSuperArray-PutO"}

protected procedure PutO(const index: integer; const Value:
ISuperObject);

##### GetB {#getb-1 .unnumbered}

[\[superobject.TSuperArray-GetB\]]{#superobject.TSuperArray-GetB
label="superobject.TSuperArray-GetB"}

protected function GetB(const index: integer): Boolean;

##### PutB {#putb-1 .unnumbered}

[\[superobject.TSuperArray-PutB\]]{#superobject.TSuperArray-PutB
label="superobject.TSuperArray-PutB"}

protected procedure PutB(const index: integer; Value: Boolean);

##### GetI {#geti-1 .unnumbered}

[\[superobject.TSuperArray-GetI\]]{#superobject.TSuperArray-GetI
label="superobject.TSuperArray-GetI"}

protected function GetI(const index: integer): SuperInt;

##### PutI {#puti-1 .unnumbered}

[\[superobject.TSuperArray-PutI\]]{#superobject.TSuperArray-PutI
label="superobject.TSuperArray-PutI"}

protected procedure PutI(const index: integer; Value: SuperInt);

##### GetD {#getd-1 .unnumbered}

[\[superobject.TSuperArray-GetD\]]{#superobject.TSuperArray-GetD
label="superobject.TSuperArray-GetD"}

protected function GetD(const index: integer): Double;

##### PutD {#putd-1 .unnumbered}

[\[superobject.TSuperArray-PutD\]]{#superobject.TSuperArray-PutD
label="superobject.TSuperArray-PutD"}

protected procedure PutD(const index: integer; Value: Double);

##### GetC {#getc-1 .unnumbered}

[\[superobject.TSuperArray-GetC\]]{#superobject.TSuperArray-GetC
label="superobject.TSuperArray-GetC"}

protected function GetC(const index: integer): Currency;

##### PutC {#putc-1 .unnumbered}

[\[superobject.TSuperArray-PutC\]]{#superobject.TSuperArray-PutC
label="superobject.TSuperArray-PutC"}

protected procedure PutC(const index: integer; Value: Currency);

##### GetS {#gets-1 .unnumbered}

[\[superobject.TSuperArray-GetS\]]{#superobject.TSuperArray-GetS
label="superobject.TSuperArray-GetS"}

protected function GetS(const index: integer): SOString;

##### PutS {#puts-1 .unnumbered}

[\[superobject.TSuperArray-PutS\]]{#superobject.TSuperArray-PutS
label="superobject.TSuperArray-PutS"}

protected procedure PutS(const index: integer; const Value: SOString);

##### GetM {#getm-1 .unnumbered}

[\[superobject.TSuperArray-GetM\]]{#superobject.TSuperArray-GetM
label="superobject.TSuperArray-GetM"}

protected function GetM(const index: integer): TSuperMethod;

##### PutM {#putm-1 .unnumbered}

[\[superobject.TSuperArray-PutM\]]{#superobject.TSuperArray-PutM
label="superobject.TSuperArray-PutM"}

protected procedure PutM(const index: integer; Value: TSuperMethod);

##### GetN {#getn-1 .unnumbered}

[\[superobject.TSuperArray-GetN\]]{#superobject.TSuperArray-GetN
label="superobject.TSuperArray-GetN"}

protected function GetN(const index: integer): ISuperObject;

##### PutN {#putn-1 .unnumbered}

[\[superobject.TSuperArray-PutN\]]{#superobject.TSuperArray-PutN
label="superobject.TSuperArray-PutN"}

protected procedure PutN(const index: integer; const Value:
ISuperObject);

##### Create {#create-41 .unnumbered}

[\[superobject.TSuperArray-Create\]]{#superobject.TSuperArray-Create
label="superobject.TSuperArray-Create"}

public constructor Create; virtual;

##### Destroy {#destroy-24 .unnumbered}

[\[superobject.TSuperArray-Destroy\]]{#superobject.TSuperArray-Destroy
label="superobject.TSuperArray-Destroy"}

public destructor Destroy; override;

##### Add {#add-4 .unnumbered}

[\[superobject.TSuperArray-Add\]]{#superobject.TSuperArray-Add
label="superobject.TSuperArray-Add"}

public function Add(const Data: ISuperObject): Integer; overload;

##### Add {#add-5 .unnumbered}

[\[superobject.TSuperArray-Add\]]{#superobject.TSuperArray-Add
label="superobject.TSuperArray-Add"}

public function Add(Data: SuperInt): Integer; overload;

##### Add {#add-6 .unnumbered}

[\[superobject.TSuperArray-Add\]]{#superobject.TSuperArray-Add
label="superobject.TSuperArray-Add"}

public function Add(const Data: SOString): Integer; overload;

##### Add {#add-7 .unnumbered}

[\[superobject.TSuperArray-Add\]]{#superobject.TSuperArray-Add
label="superobject.TSuperArray-Add"}

public function Add(Data: Boolean): Integer; overload;

##### Add {#add-8 .unnumbered}

[\[superobject.TSuperArray-Add\]]{#superobject.TSuperArray-Add
label="superobject.TSuperArray-Add"}

public function Add(Data: Double): Integer; overload;

##### AddC {#addc .unnumbered}

[\[superobject.TSuperArray-AddC\]]{#superobject.TSuperArray-AddC
label="superobject.TSuperArray-AddC"}

public function AddC(const Data: Currency): Integer;

##### Delete {#delete-7 .unnumbered}

[\[superobject.TSuperArray-Delete\]]{#superobject.TSuperArray-Delete
label="superobject.TSuperArray-Delete"}

public function Delete(index: Integer): ISuperObject;

##### Insert {#insert-7 .unnumbered}

[\[superobject.TSuperArray-Insert\]]{#superobject.TSuperArray-Insert
label="superobject.TSuperArray-Insert"}

public procedure Insert(index: Integer; const value: ISuperObject);

##### Clear {#clear-8 .unnumbered}

[\[superobject.TSuperArray-Clear\]]{#superobject.TSuperArray-Clear
label="superobject.TSuperArray-Clear"}

public procedure Clear(all: boolean = false);

##### Pack {#pack-1 .unnumbered}

[\[superobject.TSuperArray-Pack\]]{#superobject.TSuperArray-Pack
label="superobject.TSuperArray-Pack"}

public procedure Pack(all: boolean);

### **TSuperWriter Class** {#tsuperwriter-class .unnumbered}

### TSuperWriter Class {#tsuperwriter-class-1 .unnumbered}

[\[superobject.TSuperWriter\]]{#superobject.TSuperWriter
label="superobject.TSuperWriter"}

#### **Hierarchy** {#hierarchy-103 .unnumbered}

TSuperWriter $>$ TObject

#### **Methods** {#methods-88 .unnumbered}

##### Append {#append .unnumbered}

[\[superobject.TSuperWriter-Append\]]{#superobject.TSuperWriter-Append
label="superobject.TSuperWriter-Append"}

public function Append(buf: PSOChar; Size: Integer): Integer; overload;
virtual; abstract;

abstact methods to overide

##### Append {#append-1 .unnumbered}

[\[superobject.TSuperWriter-Append\]]{#superobject.TSuperWriter-Append
label="superobject.TSuperWriter-Append"}

public function Append(buf: PSOChar): Integer; overload; virtual;
abstract;

##### Reset {#reset .unnumbered}

[\[superobject.TSuperWriter-Reset\]]{#superobject.TSuperWriter-Reset
label="superobject.TSuperWriter-Reset"}

public procedure Reset; virtual; abstract;

### **TSuperWriterString Class** {#tsuperwriterstring-class .unnumbered}

### TSuperWriterString Class {#tsuperwriterstring-class-1 .unnumbered}

[\[superobject.TSuperWriterString\]]{#superobject.TSuperWriterString
label="superobject.TSuperWriterString"}

#### **Hierarchy** {#hierarchy-104 .unnumbered}

TSuperWriterString $>$

TSuperWriter

([\[superobject.TSuperWriter\]](#superobject.TSuperWriter){reference-type="ref"
reference="superobject.TSuperWriter"}) $>$ TObject

#### **Properties** {#properties-26 .unnumbered}

[\[superobject.TSuperWriterString-Data\]]{#superobject.TSuperWriterString-Data
label="superobject.TSuperWriterString-Data"}

public property Data: PSOChar read FBuf;

[\[superobject.TSuperWriterString-Size\]]{#superobject.TSuperWriterString-Size
label="superobject.TSuperWriterString-Size"}

public property Size: Integer read FSize;

[\[superobject.TSuperWriterString-Position\]]{#superobject.TSuperWriterString-Position
label="superobject.TSuperWriterString-Position"}

public property Position: integer read FBPos;

#### **Methods** {#methods-89 .unnumbered}

##### Append {#append-2 .unnumbered}

[\[superobject.TSuperWriterString-Append\]]{#superobject.TSuperWriterString-Append
label="superobject.TSuperWriterString-Append"}

public function Append(buf: PSOChar; Size: Integer): Integer; overload;
override;

##### Append {#append-3 .unnumbered}

[\[superobject.TSuperWriterString-Append\]]{#superobject.TSuperWriterString-Append
label="superobject.TSuperWriterString-Append"}

public function Append(buf: PSOChar): Integer; overload; override;

##### Reset {#reset-1 .unnumbered}

[\[superobject.TSuperWriterString-Reset\]]{#superobject.TSuperWriterString-Reset
label="superobject.TSuperWriterString-Reset"}

public procedure Reset; override;

##### TrimRight {#trimright .unnumbered}

[\[superobject.TSuperWriterString-TrimRight\]]{#superobject.TSuperWriterString-TrimRight
label="superobject.TSuperWriterString-TrimRight"}

public procedure TrimRight;

##### Create {#create-42 .unnumbered}

[\[superobject.TSuperWriterString-Create\]]{#superobject.TSuperWriterString-Create
label="superobject.TSuperWriterString-Create"}

public constructor Create; virtual;

##### Destroy {#destroy-25 .unnumbered}

[\[superobject.TSuperWriterString-Destroy\]]{#superobject.TSuperWriterString-Destroy
label="superobject.TSuperWriterString-Destroy"}

public destructor Destroy; override;

##### GetString {#getstring .unnumbered}

[\[superobject.TSuperWriterString-GetString\]]{#superobject.TSuperWriterString-GetString
label="superobject.TSuperWriterString-GetString"}

public function GetString: SOString;

### **TSuperWriterStream Class** {#tsuperwriterstream-class .unnumbered}

### TSuperWriterStream Class {#tsuperwriterstream-class-1 .unnumbered}

[\[superobject.TSuperWriterStream\]]{#superobject.TSuperWriterStream
label="superobject.TSuperWriterStream"}

#### **Hierarchy** {#hierarchy-105 .unnumbered}

TSuperWriterStream $>$

TSuperWriter

([\[superobject.TSuperWriter\]](#superobject.TSuperWriter){reference-type="ref"
reference="superobject.TSuperWriter"}) $>$ TObject

#### **Methods** {#methods-90 .unnumbered}

##### Append {#append-4 .unnumbered}

[\[superobject.TSuperWriterStream-Append\]]{#superobject.TSuperWriterStream-Append
label="superobject.TSuperWriterStream-Append"}

public function Append(buf: PSOChar): Integer; override;

##### Reset {#reset-2 .unnumbered}

[\[superobject.TSuperWriterStream-Reset\]]{#superobject.TSuperWriterStream-Reset
label="superobject.TSuperWriterStream-Reset"}

public procedure Reset; override;

##### Create {#create-43 .unnumbered}

[\[superobject.TSuperWriterStream-Create\]]{#superobject.TSuperWriterStream-Create
label="superobject.TSuperWriterStream-Create"}

public constructor Create(AStream: TStream); reintroduce; virtual;

### **TSuperAnsiWriterStream Class** {#tsuperansiwriterstream-class .unnumbered}

### TSuperAnsiWriterStream Class {#tsuperansiwriterstream-class-1 .unnumbered}

[\[superobject.TSuperAnsiWriterStream\]]{#superobject.TSuperAnsiWriterStream
label="superobject.TSuperAnsiWriterStream"}

#### **Hierarchy** {#hierarchy-106 .unnumbered}

TSuperAnsiWriterStream $>$

TSuperWriterStream

([\[superobject.TSuperWriterStream\]](#superobject.TSuperWriterStream){reference-type="ref"
reference="superobject.TSuperWriterStream"}) $>$

TSuperWriter

([\[superobject.TSuperWriter\]](#superobject.TSuperWriter){reference-type="ref"
reference="superobject.TSuperWriter"}) $>$ TObject

#### **Methods** {#methods-91 .unnumbered}

##### Append {#append-5 .unnumbered}

[\[superobject.TSuperAnsiWriterStream-Append\]]{#superobject.TSuperAnsiWriterStream-Append
label="superobject.TSuperAnsiWriterStream-Append"}

public function Append(buf: PSOChar; Size: Integer): Integer; override;

### **TSuperUnicodeWriterStream Class** {#tsuperunicodewriterstream-class .unnumbered}

### TSuperUnicodeWriterStream Class {#tsuperunicodewriterstream-class-1 .unnumbered}

[\[superobject.TSuperUnicodeWriterStream\]]{#superobject.TSuperUnicodeWriterStream
label="superobject.TSuperUnicodeWriterStream"}

#### **Hierarchy** {#hierarchy-107 .unnumbered}

TSuperUnicodeWriterStream $>$

TSuperWriterStream

([\[superobject.TSuperWriterStream\]](#superobject.TSuperWriterStream){reference-type="ref"
reference="superobject.TSuperWriterStream"}) $>$

TSuperWriter

([\[superobject.TSuperWriter\]](#superobject.TSuperWriter){reference-type="ref"
reference="superobject.TSuperWriter"}) $>$ TObject

#### **Methods** {#methods-92 .unnumbered}

##### Append {#append-6 .unnumbered}

[\[superobject.TSuperUnicodeWriterStream-Append\]]{#superobject.TSuperUnicodeWriterStream-Append
label="superobject.TSuperUnicodeWriterStream-Append"}

public function Append(buf: PSOChar; Size: Integer): Integer; override;

### **TSuperWriterFake Class** {#tsuperwriterfake-class .unnumbered}

### TSuperWriterFake Class {#tsuperwriterfake-class-1 .unnumbered}

[\[superobject.TSuperWriterFake\]]{#superobject.TSuperWriterFake
label="superobject.TSuperWriterFake"}

#### **Hierarchy** {#hierarchy-108 .unnumbered}

TSuperWriterFake $>$

TSuperWriter

([\[superobject.TSuperWriter\]](#superobject.TSuperWriter){reference-type="ref"
reference="superobject.TSuperWriter"}) $>$ TObject

#### **Properties** {#properties-27 .unnumbered}

[\[superobject.TSuperWriterFake-size\]]{#superobject.TSuperWriterFake-size
label="superobject.TSuperWriterFake-size"}

public property size: integer read FSize;

#### **Methods** {#methods-93 .unnumbered}

##### Append {#append-7 .unnumbered}

[\[superobject.TSuperWriterFake-Append\]]{#superobject.TSuperWriterFake-Append
label="superobject.TSuperWriterFake-Append"}

public function Append(buf: PSOChar; Size: Integer): Integer; override;

##### Append {#append-8 .unnumbered}

[\[superobject.TSuperWriterFake-Append\]]{#superobject.TSuperWriterFake-Append
label="superobject.TSuperWriterFake-Append"}

public function Append(buf: PSOChar): Integer; override;

##### Reset {#reset-3 .unnumbered}

[\[superobject.TSuperWriterFake-Reset\]]{#superobject.TSuperWriterFake-Reset
label="superobject.TSuperWriterFake-Reset"}

public procedure Reset; override;

##### Create {#create-44 .unnumbered}

[\[superobject.TSuperWriterFake-Create\]]{#superobject.TSuperWriterFake-Create
label="superobject.TSuperWriterFake-Create"}

public constructor Create; reintroduce; virtual;

### **TSuperWriterSock Class** {#tsuperwritersock-class .unnumbered}

### TSuperWriterSock Class {#tsuperwritersock-class-1 .unnumbered}

[\[superobject.TSuperWriterSock\]]{#superobject.TSuperWriterSock
label="superobject.TSuperWriterSock"}

#### **Hierarchy** {#hierarchy-109 .unnumbered}

TSuperWriterSock $>$

TSuperWriter

([\[superobject.TSuperWriter\]](#superobject.TSuperWriter){reference-type="ref"
reference="superobject.TSuperWriter"}) $>$ TObject

#### **Properties** {#properties-28 .unnumbered}

[\[superobject.TSuperWriterSock-Socket\]]{#superobject.TSuperWriterSock-Socket
label="superobject.TSuperWriterSock-Socket"}

public property Socket: longint read FSocket;

[\[superobject.TSuperWriterSock-Size\]]{#superobject.TSuperWriterSock-Size
label="superobject.TSuperWriterSock-Size"}

public property Size: Integer read FSize;

#### **Methods** {#methods-94 .unnumbered}

##### Append {#append-9 .unnumbered}

[\[superobject.TSuperWriterSock-Append\]]{#superobject.TSuperWriterSock-Append
label="superobject.TSuperWriterSock-Append"}

public function Append(buf: PSOChar; Size: Integer): Integer; override;

##### Append {#append-10 .unnumbered}

[\[superobject.TSuperWriterSock-Append\]]{#superobject.TSuperWriterSock-Append
label="superobject.TSuperWriterSock-Append"}

public function Append(buf: PSOChar): Integer; override;

##### Reset {#reset-4 .unnumbered}

[\[superobject.TSuperWriterSock-Reset\]]{#superobject.TSuperWriterSock-Reset
label="superobject.TSuperWriterSock-Reset"}

public procedure Reset; override;

##### Create {#create-45 .unnumbered}

[\[superobject.TSuperWriterSock-Create\]]{#superobject.TSuperWriterSock-Create
label="superobject.TSuperWriterSock-Create"}

public constructor Create(ASocket: longint); reintroduce; virtual;

### **TSuperTokenerSrec Record** {#tsupertokenersrec-record .unnumbered}

### TSuperTokenerSrec Record {#tsupertokenersrec-record-1 .unnumbered}

[\[superobject.TSuperTokenerSrec\]]{#superobject.TSuperTokenerSrec
label="superobject.TSuperTokenerSrec"}

#### **Fields** {#fields-22 .unnumbered}

[\[superobject.TSuperTokenerSrec-state\]]{#superobject.TSuperTokenerSrec-state
label="superobject.TSuperTokenerSrec-state"}

state: TSuperTokenerState;

[\[superobject.TSuperTokenerSrec-saved\_state\]]{#superobject.TSuperTokenerSrec-saved_state
label="superobject.TSuperTokenerSrec-saved_state"}

saved\_state: TSuperTokenerState;

[\[superobject.TSuperTokenerSrec-obj\]]{#superobject.TSuperTokenerSrec-obj
label="superobject.TSuperTokenerSrec-obj"}

obj: ISuperObject;

[\[superobject.TSuperTokenerSrec-current\]]{#superobject.TSuperTokenerSrec-current
label="superobject.TSuperTokenerSrec-current"}

current: ISuperObject;

[\[superobject.TSuperTokenerSrec-field\_name\]]{#superobject.TSuperTokenerSrec-field_name
label="superobject.TSuperTokenerSrec-field_name"}

field\_name: SOString;

[\[superobject.TSuperTokenerSrec-parent\]]{#superobject.TSuperTokenerSrec-parent
label="superobject.TSuperTokenerSrec-parent"}

parent: ISuperObject;

[\[superobject.TSuperTokenerSrec-gparent\]]{#superobject.TSuperTokenerSrec-gparent
label="superobject.TSuperTokenerSrec-gparent"}

gparent: ISuperObject;

### **TSuperTokenizer Class** {#tsupertokenizer-class .unnumbered}

### TSuperTokenizer Class {#tsupertokenizer-class-1 .unnumbered}

[\[superobject.TSuperTokenizer\]]{#superobject.TSuperTokenizer
label="superobject.TSuperTokenizer"}

#### **Hierarchy** {#hierarchy-110 .unnumbered}

TSuperTokenizer $>$ TObject

#### **Fields** {#fields-23 .unnumbered}

[\[superobject.TSuperTokenizer-str\]]{#superobject.TSuperTokenizer-str
label="superobject.TSuperTokenizer-str"}

public str: PSOChar;

[\[superobject.TSuperTokenizer-pb\]]{#superobject.TSuperTokenizer-pb
label="superobject.TSuperTokenizer-pb"}

public pb: TSuperWriterString;

[\[superobject.TSuperTokenizer-depth\]]{#superobject.TSuperTokenizer-depth
label="superobject.TSuperTokenizer-depth"}

public depth: Integer;

[\[superobject.TSuperTokenizer-is\_double\]]{#superobject.TSuperTokenizer-is_double
label="superobject.TSuperTokenizer-is_double"}

public is\_double: Integer;

[\[superobject.TSuperTokenizer-floatcount\]]{#superobject.TSuperTokenizer-floatcount
label="superobject.TSuperTokenizer-floatcount"}

public floatcount: Integer;

[\[superobject.TSuperTokenizer-st\_pos\]]{#superobject.TSuperTokenizer-st_pos
label="superobject.TSuperTokenizer-st_pos"}

public st\_pos: Integer;

[\[superobject.TSuperTokenizer-char\_offset\]]{#superobject.TSuperTokenizer-char_offset
label="superobject.TSuperTokenizer-char_offset"}

public char\_offset: Integer;

[\[superobject.TSuperTokenizer-err\]]{#superobject.TSuperTokenizer-err
label="superobject.TSuperTokenizer-err"}

public err: TSuperTokenizerError;

[\[superobject.TSuperTokenizer-ucs\_char\]]{#superobject.TSuperTokenizer-ucs_char
label="superobject.TSuperTokenizer-ucs_char"}

public ucs\_char: Word;

[\[superobject.TSuperTokenizer-quote\_char\]]{#superobject.TSuperTokenizer-quote_char
label="superobject.TSuperTokenizer-quote_char"}

public quote\_char: SOChar;

[\[superobject.TSuperTokenizer-stack\]]{#superobject.TSuperTokenizer-stack
label="superobject.TSuperTokenizer-stack"}

public stack: array\[0..SUPER\_TOKENER\_MAX\_DEPTH-1\] of
TSuperTokenerSrec;

[\[superobject.TSuperTokenizer-line\]]{#superobject.TSuperTokenizer-line
label="superobject.TSuperTokenizer-line"}

public line: Integer;

[\[superobject.TSuperTokenizer-col\]]{#superobject.TSuperTokenizer-col
label="superobject.TSuperTokenizer-col"}

public col: Integer;

#### **Methods** {#methods-95 .unnumbered}

##### Create {#create-46 .unnumbered}

[\[superobject.TSuperTokenizer-Create\]]{#superobject.TSuperTokenizer-Create
label="superobject.TSuperTokenizer-Create"}

public constructor Create; virtual;

##### Destroy {#destroy-26 .unnumbered}

[\[superobject.TSuperTokenizer-Destroy\]]{#superobject.TSuperTokenizer-Destroy
label="superobject.TSuperTokenizer-Destroy"}

public destructor Destroy; override;

##### ResetLevel {#resetlevel .unnumbered}

[\[superobject.TSuperTokenizer-ResetLevel\]]{#superobject.TSuperTokenizer-ResetLevel
label="superobject.TSuperTokenizer-ResetLevel"}

public procedure ResetLevel(adepth: integer);

##### Reset {#reset-5 .unnumbered}

[\[superobject.TSuperTokenizer-Reset\]]{#superobject.TSuperTokenizer-Reset
label="superobject.TSuperTokenizer-Reset"}

public procedure Reset;

### **TSuperEnumerator Class** {#tsuperenumerator-class .unnumbered}

### TSuperEnumerator Class {#tsuperenumerator-class-1 .unnumbered}

[\[superobject.TSuperEnumerator\]]{#superobject.TSuperEnumerator
label="superobject.TSuperEnumerator"}

#### **Hierarchy** {#hierarchy-111 .unnumbered}

TSuperEnumerator $>$ TObject

#### **Properties** {#properties-29 .unnumbered}

[\[superobject.TSuperEnumerator-Current\]]{#superobject.TSuperEnumerator-Current
label="superobject.TSuperEnumerator-Current"}

public property Current: ISuperObject read GetCurrent;

#### **Methods** {#methods-96 .unnumbered}

##### Create {#create-47 .unnumbered}

[\[superobject.TSuperEnumerator-Create\]]{#superobject.TSuperEnumerator-Create
label="superobject.TSuperEnumerator-Create"}

public constructor Create(const obj: ISuperObject); virtual;

##### Destroy {#destroy-27 .unnumbered}

[\[superobject.TSuperEnumerator-Destroy\]]{#superobject.TSuperEnumerator-Destroy
label="superobject.TSuperEnumerator-Destroy"}

public destructor Destroy; override;

##### MoveNext {#movenext-1 .unnumbered}

[\[superobject.TSuperEnumerator-MoveNext\]]{#superobject.TSuperEnumerator-MoveNext
label="superobject.TSuperEnumerator-MoveNext"}

public function MoveNext: Boolean;

##### GetCurrent {#getcurrent .unnumbered}

[\[superobject.TSuperEnumerator-GetCurrent\]]{#superobject.TSuperEnumerator-GetCurrent
label="superobject.TSuperEnumerator-GetCurrent"}

public function GetCurrent: ISuperObject;

### **ISuperObject Interface** {#isuperobject-interface .unnumbered}

### ISuperObject Interface {#isuperobject-interface-1 .unnumbered}

[\[superobject.ISuperObject\]]{#superobject.ISuperObject
label="superobject.ISuperObject"}

#### **Hierarchy** {#hierarchy-112 .unnumbered}

ISuperObject $>$ IInterface

#### **Properties** {#properties-30 .unnumbered}

[\[superobject.ISuperObject-N\]]{#superobject.ISuperObject-N
label="superobject.ISuperObject-N"}

public property N\[constpath:SOString\]: ISuperObject read GetN write
PutN;

[\[superobject.ISuperObject-O\]]{#superobject.ISuperObject-O
label="superobject.ISuperObject-O"}

public property O\[constpath:SOString\]: ISuperObject read GetO write
PutO;

[\[superobject.ISuperObject-B\]]{#superobject.ISuperObject-B
label="superobject.ISuperObject-B"}

public property B\[constpath:SOString\]: boolean read GetB write PutB;

[\[superobject.ISuperObject-I\]]{#superobject.ISuperObject-I
label="superobject.ISuperObject-I"}

public property I\[constpath:SOString\]: SuperInt read GetI write PutI;

[\[superobject.ISuperObject-D\]]{#superobject.ISuperObject-D
label="superobject.ISuperObject-D"}

public property D\[constpath:SOString\]: Double read GetD write PutD;

[\[superobject.ISuperObject-C\]]{#superobject.ISuperObject-C
label="superobject.ISuperObject-C"}

public property C\[constpath:SOString\]: Currency read GetC write PutC;

[\[superobject.ISuperObject-S\]]{#superobject.ISuperObject-S
label="superobject.ISuperObject-S"}

public property S\[constpath:SOString\]: SOString read GetS write PutS;

[\[superobject.ISuperObject-M\]]{#superobject.ISuperObject-M
label="superobject.ISuperObject-M"}

public property M\[constpath:SOString\]: TSuperMethod read GetM write
PutM;

[\[superobject.ISuperObject-A\]]{#superobject.ISuperObject-A
label="superobject.ISuperObject-A"}

public property A\[constpath:SOString\]: TSuperArray read GetA;

[\[superobject.ISuperObject-DataType\]]{#superobject.ISuperObject-DataType
label="superobject.ISuperObject-DataType"}

public property DataType: TSuperType read GetDataType;

[\[superobject.ISuperObject-Processing\]]{#superobject.ISuperObject-Processing
label="superobject.ISuperObject-Processing"}

public property Processing: boolean read GetProcessing write
SetProcessing;

[\[superobject.ISuperObject-DataPtr\]]{#superobject.ISuperObject-DataPtr
label="superobject.ISuperObject-DataPtr"}

public property DataPtr: Pointer read GetDataPtr write SetDataPtr;

#### **Methods** {#methods-97 .unnumbered}

##### GetEnumerator {#getenumerator-3 .unnumbered}

[\[superobject.ISuperObject-GetEnumerator\]]{#superobject.ISuperObject-GetEnumerator
label="superobject.ISuperObject-GetEnumerator"}

public function GetEnumerator: TSuperEnumerator;

##### GetDataType {#getdatatype .unnumbered}

[\[superobject.ISuperObject-GetDataType\]]{#superobject.ISuperObject-GetDataType
label="superobject.ISuperObject-GetDataType"}

public function GetDataType: TSuperType;

##### GetProcessing {#getprocessing .unnumbered}

[\[superobject.ISuperObject-GetProcessing\]]{#superobject.ISuperObject-GetProcessing
label="superobject.ISuperObject-GetProcessing"}

public function GetProcessing: boolean;

##### SetProcessing {#setprocessing .unnumbered}

[\[superobject.ISuperObject-SetProcessing\]]{#superobject.ISuperObject-SetProcessing
label="superobject.ISuperObject-SetProcessing"}

public procedure SetProcessing(value: boolean);

##### ForcePath {#forcepath .unnumbered}

[\[superobject.ISuperObject-ForcePath\]]{#superobject.ISuperObject-ForcePath
label="superobject.ISuperObject-ForcePath"}

public function ForcePath(const path: SOString; dataType: TSuperType =
stObject): ISuperObject;

##### Format {#format .unnumbered}

[\[superobject.ISuperObject-Format\]]{#superobject.ISuperObject-Format
label="superobject.ISuperObject-Format"}

public function Format(const str: SOString; BeginSep: SOChar = '%';
EndSep: SOChar = '%'): SOString;

##### GetO {#geto-2 .unnumbered}

[\[superobject.ISuperObject-GetO\]]{#superobject.ISuperObject-GetO
label="superobject.ISuperObject-GetO"}

public function GetO(const path: SOString): ISuperObject;

##### PutO {#puto-2 .unnumbered}

[\[superobject.ISuperObject-PutO\]]{#superobject.ISuperObject-PutO
label="superobject.ISuperObject-PutO"}

public procedure PutO(const path: SOString; const Value: ISuperObject);

##### GetB {#getb-2 .unnumbered}

[\[superobject.ISuperObject-GetB\]]{#superobject.ISuperObject-GetB
label="superobject.ISuperObject-GetB"}

public function GetB(const path: SOString): Boolean;

##### PutB {#putb-2 .unnumbered}

[\[superobject.ISuperObject-PutB\]]{#superobject.ISuperObject-PutB
label="superobject.ISuperObject-PutB"}

public procedure PutB(const path: SOString; Value: Boolean);

##### GetI {#geti-2 .unnumbered}

[\[superobject.ISuperObject-GetI\]]{#superobject.ISuperObject-GetI
label="superobject.ISuperObject-GetI"}

public function GetI(const path: SOString): SuperInt;

##### PutI {#puti-2 .unnumbered}

[\[superobject.ISuperObject-PutI\]]{#superobject.ISuperObject-PutI
label="superobject.ISuperObject-PutI"}

public procedure PutI(const path: SOString; Value: SuperInt);

##### GetD {#getd-2 .unnumbered}

[\[superobject.ISuperObject-GetD\]]{#superobject.ISuperObject-GetD
label="superobject.ISuperObject-GetD"}

public function GetD(const path: SOString): Double;

##### PutC {#putc-2 .unnumbered}

[\[superobject.ISuperObject-PutC\]]{#superobject.ISuperObject-PutC
label="superobject.ISuperObject-PutC"}

public procedure PutC(const path: SOString; Value: Currency);

##### GetC {#getc-2 .unnumbered}

[\[superobject.ISuperObject-GetC\]]{#superobject.ISuperObject-GetC
label="superobject.ISuperObject-GetC"}

public function GetC(const path: SOString): Currency;

##### PutD {#putd-2 .unnumbered}

[\[superobject.ISuperObject-PutD\]]{#superobject.ISuperObject-PutD
label="superobject.ISuperObject-PutD"}

public procedure PutD(const path: SOString; Value: Double);

##### GetS {#gets-2 .unnumbered}

[\[superobject.ISuperObject-GetS\]]{#superobject.ISuperObject-GetS
label="superobject.ISuperObject-GetS"}

public function GetS(const path: SOString): SOString;

##### PutS {#puts-2 .unnumbered}

[\[superobject.ISuperObject-PutS\]]{#superobject.ISuperObject-PutS
label="superobject.ISuperObject-PutS"}

public procedure PutS(const path: SOString; const Value: SOString);

##### GetM {#getm-2 .unnumbered}

[\[superobject.ISuperObject-GetM\]]{#superobject.ISuperObject-GetM
label="superobject.ISuperObject-GetM"}

public function GetM(const path: SOString): TSuperMethod;

##### PutM {#putm-2 .unnumbered}

[\[superobject.ISuperObject-PutM\]]{#superobject.ISuperObject-PutM
label="superobject.ISuperObject-PutM"}

public procedure PutM(const path: SOString; Value: TSuperMethod);

##### GetA {#geta .unnumbered}

[\[superobject.ISuperObject-GetA\]]{#superobject.ISuperObject-GetA
label="superobject.ISuperObject-GetA"}

public function GetA(const path: SOString): TSuperArray;

##### GetN {#getn-2 .unnumbered}

[\[superobject.ISuperObject-GetN\]]{#superobject.ISuperObject-GetN
label="superobject.ISuperObject-GetN"}

public function GetN(const path: SOString): ISuperObject;

Null Object Design patern

##### PutN {#putn-2 .unnumbered}

[\[superobject.ISuperObject-PutN\]]{#superobject.ISuperObject-PutN
label="superobject.ISuperObject-PutN"}

public procedure PutN(const path: SOString; const Value: ISuperObject);

##### Write {#write .unnumbered}

[\[superobject.ISuperObject-Write\]]{#superobject.ISuperObject-Write
label="superobject.ISuperObject-Write"}

public function Write(writer: TSuperWriter; indent: boolean; escape:
boolean; level: integer): Integer;

Writers

##### SaveTo {#saveto .unnumbered}

[\[superobject.ISuperObject-SaveTo\]]{#superobject.ISuperObject-SaveTo
label="superobject.ISuperObject-SaveTo"}

public function SaveTo(stream: TStream; indent: boolean = false; escape:
boolean = true): integer; overload;

##### SaveTo {#saveto-1 .unnumbered}

[\[superobject.ISuperObject-SaveTo\]]{#superobject.ISuperObject-SaveTo
label="superobject.ISuperObject-SaveTo"}

public function SaveTo(const FileName: string; indent: boolean = false;
escape: boolean = true): integer; overload;

##### SaveTo {#saveto-2 .unnumbered}

[\[superobject.ISuperObject-SaveTo\]]{#superobject.ISuperObject-SaveTo
label="superobject.ISuperObject-SaveTo"}

public function SaveTo(socket: longint; indent: boolean = false; escape:
boolean = true): integer; overload;

##### CalcSize {#calcsize .unnumbered}

[\[superobject.ISuperObject-CalcSize\]]{#superobject.ISuperObject-CalcSize
label="superobject.ISuperObject-CalcSize"}

public function CalcSize(indent: boolean = false; escape: boolean =
true): integer;

##### AsBoolean {#asboolean .unnumbered}

[\[superobject.ISuperObject-AsBoolean\]]{#superobject.ISuperObject-AsBoolean
label="superobject.ISuperObject-AsBoolean"}

public function AsBoolean: Boolean;

convert

##### AsInteger {#asinteger .unnumbered}

[\[superobject.ISuperObject-AsInteger\]]{#superobject.ISuperObject-AsInteger
label="superobject.ISuperObject-AsInteger"}

public function AsInteger: SuperInt;

##### AsDouble {#asdouble .unnumbered}

[\[superobject.ISuperObject-AsDouble\]]{#superobject.ISuperObject-AsDouble
label="superobject.ISuperObject-AsDouble"}

public function AsDouble: Double;

##### AsCurrency {#ascurrency .unnumbered}

[\[superobject.ISuperObject-AsCurrency\]]{#superobject.ISuperObject-AsCurrency
label="superobject.ISuperObject-AsCurrency"}

public function AsCurrency: Currency;

##### AsString {#asstring-1 .unnumbered}

[\[superobject.ISuperObject-AsString\]]{#superobject.ISuperObject-AsString
label="superobject.ISuperObject-AsString"}

public function AsString: SOString;

##### AsArray {#asarray .unnumbered}

[\[superobject.ISuperObject-AsArray\]]{#superobject.ISuperObject-AsArray
label="superobject.ISuperObject-AsArray"}

public function AsArray: TSuperArray;

##### AsObject {#asobject .unnumbered}

[\[superobject.ISuperObject-AsObject\]]{#superobject.ISuperObject-AsObject
label="superobject.ISuperObject-AsObject"}

public function AsObject: TSuperTableString;

##### AsMethod {#asmethod .unnumbered}

[\[superobject.ISuperObject-AsMethod\]]{#superobject.ISuperObject-AsMethod
label="superobject.ISuperObject-AsMethod"}

public function AsMethod: TSuperMethod;

##### AsJSon {#asjson .unnumbered}

[\[superobject.ISuperObject-AsJSon\]]{#superobject.ISuperObject-AsJSon
label="superobject.ISuperObject-AsJSon"}

public function AsJSon(indent: boolean = false; escape: boolean = true):
SOString;

##### Clear {#clear-9 .unnumbered}

[\[superobject.ISuperObject-Clear\]]{#superobject.ISuperObject-Clear
label="superobject.ISuperObject-Clear"}

public procedure Clear(all: boolean = false);

##### Pack {#pack-2 .unnumbered}

[\[superobject.ISuperObject-Pack\]]{#superobject.ISuperObject-Pack
label="superobject.ISuperObject-Pack"}

public procedure Pack(all: boolean = false);

##### call {#call .unnumbered}

[\[superobject.ISuperObject-call\]]{#superobject.ISuperObject-call
label="superobject.ISuperObject-call"}

public function call(const path: SOString; const param: ISuperObject =
nil): ISuperObject; overload;

##### call {#call-1 .unnumbered}

[\[superobject.ISuperObject-call\]]{#superobject.ISuperObject-call
label="superobject.ISuperObject-call"}

public function call(const path, param: SOString): ISuperObject;
overload;

##### Clone {#clone-2 .unnumbered}

[\[superobject.ISuperObject-Clone\]]{#superobject.ISuperObject-Clone
label="superobject.ISuperObject-Clone"}

public function Clone: ISuperObject;

clone a node

##### Delete {#delete-8 .unnumbered}

[\[superobject.ISuperObject-Delete\]]{#superobject.ISuperObject-Delete
label="superobject.ISuperObject-Delete"}

public function Delete(const path: SOString): ISuperObject;

##### Merge {#merge-1 .unnumbered}

[\[superobject.ISuperObject-Merge\]]{#superobject.ISuperObject-Merge
label="superobject.ISuperObject-Merge"}

public procedure Merge(const obj: ISuperObject; reference: boolean =
false); overload;

merges tow objects of same type, if reference is true then nodes are not
cloned

##### Merge {#merge-2 .unnumbered}

[\[superobject.ISuperObject-Merge\]]{#superobject.ISuperObject-Merge
label="superobject.ISuperObject-Merge"}

public procedure Merge(const str: SOString); overload;

##### Validate {#validate-2 .unnumbered}

[\[superobject.ISuperObject-Validate\]]{#superobject.ISuperObject-Validate
label="superobject.ISuperObject-Validate"}

public function Validate(const rules: SOString; const defs: SOString =
"; callback: TSuperOnValidateError = nil; sender: Pointer = nil):
boolean; overload;

validate methods

##### Validate {#validate-3 .unnumbered}

[\[superobject.ISuperObject-Validate\]]{#superobject.ISuperObject-Validate
label="superobject.ISuperObject-Validate"}

public function Validate(const rules: ISuperObject; const defs:
ISuperObject = nil; callback: TSuperOnValidateError = nil; sender:
Pointer = nil): boolean; overload;

##### Compare {#compare-2 .unnumbered}

[\[superobject.ISuperObject-Compare\]]{#superobject.ISuperObject-Compare
label="superobject.ISuperObject-Compare"}

public function Compare(const obj: ISuperObject): TSuperCompareResult;
overload;

compare

##### Compare {#compare-3 .unnumbered}

[\[superobject.ISuperObject-Compare\]]{#superobject.ISuperObject-Compare
label="superobject.ISuperObject-Compare"}

public function Compare(const str: SOString): TSuperCompareResult;
overload;

##### IsType {#istype .unnumbered}

[\[superobject.ISuperObject-IsType\]]{#superobject.ISuperObject-IsType
label="superobject.ISuperObject-IsType"}

public function IsType(AType: TSuperType): boolean;

the data type

##### GetDataPtr {#getdataptr .unnumbered}

[\[superobject.ISuperObject-GetDataPtr\]]{#superobject.ISuperObject-GetDataPtr
label="superobject.ISuperObject-GetDataPtr"}

public function GetDataPtr: Pointer;

##### SetDataPtr {#setdataptr .unnumbered}

[\[superobject.ISuperObject-SetDataPtr\]]{#superobject.ISuperObject-SetDataPtr
label="superobject.ISuperObject-SetDataPtr"}

public procedure SetDataPtr(const Value: Pointer);

### **TSuperObject Class** {#tsuperobject-class .unnumbered}

### TSuperObject Class {#tsuperobject-class-1 .unnumbered}

[\[superobject.TSuperObject\]]{#superobject.TSuperObject
label="superobject.TSuperObject"}

#### **Hierarchy** {#hierarchy-113 .unnumbered}

TSuperObject $>$ TObject

#### **Properties** {#properties-31 .unnumbered}

[\[superobject.TSuperObject-RefCount\]]{#superobject.TSuperObject-RefCount
label="superobject.TSuperObject-RefCount"}

public property RefCount: Integer read FRefCount;

[\[superobject.TSuperObject-N\]]{#superobject.TSuperObject-N
label="superobject.TSuperObject-N"}

public property N\[constpath:SOString\]: ISuperObject read GetN write
PutN;

[\[superobject.TSuperObject-O\]]{#superobject.TSuperObject-O
label="superobject.TSuperObject-O"}

public property O\[constpath:SOString\]: ISuperObject read GetO write
PutO;

[\[superobject.TSuperObject-B\]]{#superobject.TSuperObject-B
label="superobject.TSuperObject-B"}

public property B\[constpath:SOString\]: boolean read GetB write PutB;

[\[superobject.TSuperObject-I\]]{#superobject.TSuperObject-I
label="superobject.TSuperObject-I"}

public property I\[constpath:SOString\]: SuperInt read GetI write PutI;

[\[superobject.TSuperObject-D\]]{#superobject.TSuperObject-D
label="superobject.TSuperObject-D"}

public property D\[constpath:SOString\]: Double read GetD write PutD;

[\[superobject.TSuperObject-C\]]{#superobject.TSuperObject-C
label="superobject.TSuperObject-C"}

public property C\[constpath:SOString\]: Currency read GetC write PutC;

[\[superobject.TSuperObject-S\]]{#superobject.TSuperObject-S
label="superobject.TSuperObject-S"}

public property S\[constpath:SOString\]: SOString read GetS write PutS;

[\[superobject.TSuperObject-M\]]{#superobject.TSuperObject-M
label="superobject.TSuperObject-M"}

public property M\[constpath:SOString\]: TSuperMethod read GetM write
PutM;

[\[superobject.TSuperObject-A\]]{#superobject.TSuperObject-A
label="superobject.TSuperObject-A"}

public property A\[constpath:SOString\]: TSuperArray read GetA;

[\[superobject.TSuperObject-DataType\]]{#superobject.TSuperObject-DataType
label="superobject.TSuperObject-DataType"}

public property DataType: TSuperType read GetDataType;

[\[superobject.TSuperObject-DataPtr\]]{#superobject.TSuperObject-DataPtr
label="superobject.TSuperObject-DataPtr"}

public property DataPtr: Pointer read GetDataPtr write SetDataPtr;

a data pointer to link to something ele, a treeview for
example[\[superobject.TSuperObject-Processing\]]{#superobject.TSuperObject-Processing
label="superobject.TSuperObject-Processing"}

public property Processing: boolean read GetProcessing;

#### **Methods** {#methods-98 .unnumbered}

##### QueryInterface {#queryinterface .unnumbered}

[\[superobject.TSuperObject-QueryInterface\]]{#superobject.TSuperObject-QueryInterface
label="superobject.TSuperObject-QueryInterface"}

protected function QueryInterface(const iid: tguid; out obj): longint;
cdecl;

##### \_AddRef {#addref .unnumbered}

[\[superobject.TSuperObject-\_AddRef\]]{#superobject.TSuperObject-_AddRef
label="superobject.TSuperObject-_AddRef"}

protected function \_AddRef: Integer; virtual; stdcall;

##### \_Release {#release .unnumbered}

[\[superobject.TSuperObject-\_Release\]]{#superobject.TSuperObject-_Release
label="superobject.TSuperObject-_Release"}

protected function \_Release: Integer; virtual; stdcall;

##### GetO {#geto-3 .unnumbered}

[\[superobject.TSuperObject-GetO\]]{#superobject.TSuperObject-GetO
label="superobject.TSuperObject-GetO"}

protected function GetO(const path: SOString): ISuperObject;

##### PutO {#puto-3 .unnumbered}

[\[superobject.TSuperObject-PutO\]]{#superobject.TSuperObject-PutO
label="superobject.TSuperObject-PutO"}

protected procedure PutO(const path: SOString; const Value:
ISuperObject);

##### GetB {#getb-3 .unnumbered}

[\[superobject.TSuperObject-GetB\]]{#superobject.TSuperObject-GetB
label="superobject.TSuperObject-GetB"}

protected function GetB(const path: SOString): Boolean;

##### PutB {#putb-3 .unnumbered}

[\[superobject.TSuperObject-PutB\]]{#superobject.TSuperObject-PutB
label="superobject.TSuperObject-PutB"}

protected procedure PutB(const path: SOString; Value: Boolean);

##### GetI {#geti-3 .unnumbered}

[\[superobject.TSuperObject-GetI\]]{#superobject.TSuperObject-GetI
label="superobject.TSuperObject-GetI"}

protected function GetI(const path: SOString): SuperInt;

##### PutI {#puti-3 .unnumbered}

[\[superobject.TSuperObject-PutI\]]{#superobject.TSuperObject-PutI
label="superobject.TSuperObject-PutI"}

protected procedure PutI(const path: SOString; Value: SuperInt);

##### GetD {#getd-3 .unnumbered}

[\[superobject.TSuperObject-GetD\]]{#superobject.TSuperObject-GetD
label="superobject.TSuperObject-GetD"}

protected function GetD(const path: SOString): Double;

##### PutD {#putd-3 .unnumbered}

[\[superobject.TSuperObject-PutD\]]{#superobject.TSuperObject-PutD
label="superobject.TSuperObject-PutD"}

protected procedure PutD(const path: SOString; Value: Double);

##### PutC {#putc-3 .unnumbered}

[\[superobject.TSuperObject-PutC\]]{#superobject.TSuperObject-PutC
label="superobject.TSuperObject-PutC"}

protected procedure PutC(const path: SOString; Value: Currency);

##### GetC {#getc-3 .unnumbered}

[\[superobject.TSuperObject-GetC\]]{#superobject.TSuperObject-GetC
label="superobject.TSuperObject-GetC"}

protected function GetC(const path: SOString): Currency;

##### GetS {#gets-3 .unnumbered}

[\[superobject.TSuperObject-GetS\]]{#superobject.TSuperObject-GetS
label="superobject.TSuperObject-GetS"}

protected function GetS(const path: SOString): SOString;

##### PutS {#puts-3 .unnumbered}

[\[superobject.TSuperObject-PutS\]]{#superobject.TSuperObject-PutS
label="superobject.TSuperObject-PutS"}

protected procedure PutS(const path: SOString; const Value: SOString);

##### GetM {#getm-3 .unnumbered}

[\[superobject.TSuperObject-GetM\]]{#superobject.TSuperObject-GetM
label="superobject.TSuperObject-GetM"}

protected function GetM(const path: SOString): TSuperMethod;

##### PutM {#putm-3 .unnumbered}

[\[superobject.TSuperObject-PutM\]]{#superobject.TSuperObject-PutM
label="superobject.TSuperObject-PutM"}

protected procedure PutM(const path: SOString; Value: TSuperMethod);

##### GetA {#geta-1 .unnumbered}

[\[superobject.TSuperObject-GetA\]]{#superobject.TSuperObject-GetA
label="superobject.TSuperObject-GetA"}

protected function GetA(const path: SOString): TSuperArray;

##### Write {#write-1 .unnumbered}

[\[superobject.TSuperObject-Write\]]{#superobject.TSuperObject-Write
label="superobject.TSuperObject-Write"}

protected function Write(writer: TSuperWriter; indent: boolean; escape:
boolean; level: integer): Integer; virtual;

##### GetEnumerator {#getenumerator-4 .unnumbered}

[\[superobject.TSuperObject-GetEnumerator\]]{#superobject.TSuperObject-GetEnumerator
label="superobject.TSuperObject-GetEnumerator"}

public function GetEnumerator: TSuperEnumerator;

##### AfterConstruction {#afterconstruction-6 .unnumbered}

[\[superobject.TSuperObject-AfterConstruction\]]{#superobject.TSuperObject-AfterConstruction
label="superobject.TSuperObject-AfterConstruction"}

public procedure AfterConstruction; override;

##### BeforeDestruction {#beforedestruction .unnumbered}

[\[superobject.TSuperObject-BeforeDestruction\]]{#superobject.TSuperObject-BeforeDestruction
label="superobject.TSuperObject-BeforeDestruction"}

public procedure BeforeDestruction; override;

##### NewInstance {#newinstance .unnumbered}

[\[superobject.TSuperObject-NewInstance\]]{#superobject.TSuperObject-NewInstance
label="superobject.TSuperObject-NewInstance"}

public class function NewInstance: TObject; override;

##### GetProcessing {#getprocessing-1 .unnumbered}

[\[superobject.TSuperObject-GetProcessing\]]{#superobject.TSuperObject-GetProcessing
label="superobject.TSuperObject-GetProcessing"}

public function GetProcessing: boolean;

##### SetProcessing {#setprocessing-1 .unnumbered}

[\[superobject.TSuperObject-SetProcessing\]]{#superobject.TSuperObject-SetProcessing
label="superobject.TSuperObject-SetProcessing"}

public procedure SetProcessing(value: boolean);

##### SaveTo {#saveto-3 .unnumbered}

[\[superobject.TSuperObject-SaveTo\]]{#superobject.TSuperObject-SaveTo
label="superobject.TSuperObject-SaveTo"}

public function SaveTo(stream: TStream; indent: boolean = false; escape:
boolean = true): integer; overload;

Writers

##### SaveTo {#saveto-4 .unnumbered}

[\[superobject.TSuperObject-SaveTo\]]{#superobject.TSuperObject-SaveTo
label="superobject.TSuperObject-SaveTo"}

public function SaveTo(const FileName: string; indent: boolean = false;
escape: boolean = true): integer; overload;

##### SaveTo {#saveto-5 .unnumbered}

[\[superobject.TSuperObject-SaveTo\]]{#superobject.TSuperObject-SaveTo
label="superobject.TSuperObject-SaveTo"}

public function SaveTo(socket: longint; indent: boolean = false; escape:
boolean = true): integer; overload;

##### CalcSize {#calcsize-1 .unnumbered}

[\[superobject.TSuperObject-CalcSize\]]{#superobject.TSuperObject-CalcSize
label="superobject.TSuperObject-CalcSize"}

public function CalcSize(indent: boolean = false; escape: boolean =
true): integer;

##### AsJSon {#asjson-1 .unnumbered}

[\[superobject.TSuperObject-AsJSon\]]{#superobject.TSuperObject-AsJSon
label="superobject.TSuperObject-AsJSon"}

public function AsJSon(indent: boolean = false; escape: boolean = true):
SOString;

##### ParseString {#parsestring .unnumbered}

[\[superobject.TSuperObject-ParseString\]]{#superobject.TSuperObject-ParseString
label="superobject.TSuperObject-ParseString"}

public class function ParseString(s: PSOChar; strict: Boolean; partial:
boolean = true; const this: ISuperObject = nil; options:
TSuperFindOptions = \[\]; const put: ISuperObject = nil; dt: TSuperType
= stNull): ISuperObject;

parser \... owned!

##### ParseStream {#parsestream .unnumbered}

[\[superobject.TSuperObject-ParseStream\]]{#superobject.TSuperObject-ParseStream
label="superobject.TSuperObject-ParseStream"}

public class function ParseStream(stream: TStream; strict: Boolean;
partial: boolean = true; const this: ISuperObject = nil; options:
TSuperFindOptions = \[\]; const put: ISuperObject = nil; dt: TSuperType
= stNull): ISuperObject;

##### ParseFile {#parsefile .unnumbered}

[\[superobject.TSuperObject-ParseFile\]]{#superobject.TSuperObject-ParseFile
label="superobject.TSuperObject-ParseFile"}

public class function ParseFile(const FileName: string; strict: Boolean;
partial: boolean = true; const this: ISuperObject = nil; options:
TSuperFindOptions = \[\]; const put: ISuperObject = nil; dt: TSuperType
= stNull): ISuperObject;

##### ParseEx {#parseex .unnumbered}

[\[superobject.TSuperObject-ParseEx\]]{#superobject.TSuperObject-ParseEx
label="superobject.TSuperObject-ParseEx"}

public class function ParseEx(tok: TSuperTokenizer; str: PSOChar; len:
integer; strict: Boolean; const this: ISuperObject = nil; options:
TSuperFindOptions = \[\]; const put: ISuperObject = nil; dt: TSuperType
= stNull): ISuperObject;

##### Create {#create-48 .unnumbered}

[\[superobject.TSuperObject-Create\]]{#superobject.TSuperObject-Create
label="superobject.TSuperObject-Create"}

public constructor Create(jt: TSuperType = stObject); overload; virtual;

constructors / destructor

##### Create {#create-49 .unnumbered}

[\[superobject.TSuperObject-Create\]]{#superobject.TSuperObject-Create
label="superobject.TSuperObject-Create"}

public constructor Create(b: boolean); overload; virtual;

##### Create {#create-50 .unnumbered}

[\[superobject.TSuperObject-Create\]]{#superobject.TSuperObject-Create
label="superobject.TSuperObject-Create"}

public constructor Create(i: SuperInt); overload; virtual;

##### Create {#create-51 .unnumbered}

[\[superobject.TSuperObject-Create\]]{#superobject.TSuperObject-Create
label="superobject.TSuperObject-Create"}

public constructor Create(d: double); overload; virtual;

##### CreateCurrency {#createcurrency .unnumbered}

[\[superobject.TSuperObject-CreateCurrency\]]{#superobject.TSuperObject-CreateCurrency
label="superobject.TSuperObject-CreateCurrency"}

public constructor CreateCurrency(c: Currency); overload; virtual;

##### Create {#create-52 .unnumbered}

[\[superobject.TSuperObject-Create\]]{#superobject.TSuperObject-Create
label="superobject.TSuperObject-Create"}

public constructor Create(const s: SOString); overload; virtual;

##### Create {#create-53 .unnumbered}

[\[superobject.TSuperObject-Create\]]{#superobject.TSuperObject-Create
label="superobject.TSuperObject-Create"}

public constructor Create(m: TSuperMethod); overload; virtual;

##### Destroy {#destroy-28 .unnumbered}

[\[superobject.TSuperObject-Destroy\]]{#superobject.TSuperObject-Destroy
label="superobject.TSuperObject-Destroy"}

public destructor Destroy; override;

##### AsBoolean {#asboolean-1 .unnumbered}

[\[superobject.TSuperObject-AsBoolean\]]{#superobject.TSuperObject-AsBoolean
label="superobject.TSuperObject-AsBoolean"}

public function AsBoolean: Boolean; virtual;

convert

##### AsInteger {#asinteger-1 .unnumbered}

[\[superobject.TSuperObject-AsInteger\]]{#superobject.TSuperObject-AsInteger
label="superobject.TSuperObject-AsInteger"}

public function AsInteger: SuperInt; virtual;

##### AsDouble {#asdouble-1 .unnumbered}

[\[superobject.TSuperObject-AsDouble\]]{#superobject.TSuperObject-AsDouble
label="superobject.TSuperObject-AsDouble"}

public function AsDouble: Double; virtual;

##### AsCurrency {#ascurrency-1 .unnumbered}

[\[superobject.TSuperObject-AsCurrency\]]{#superobject.TSuperObject-AsCurrency
label="superobject.TSuperObject-AsCurrency"}

public function AsCurrency: Currency; virtual;

##### AsString {#asstring-2 .unnumbered}

[\[superobject.TSuperObject-AsString\]]{#superobject.TSuperObject-AsString
label="superobject.TSuperObject-AsString"}

public function AsString: SOString; virtual;

##### AsArray {#asarray-1 .unnumbered}

[\[superobject.TSuperObject-AsArray\]]{#superobject.TSuperObject-AsArray
label="superobject.TSuperObject-AsArray"}

public function AsArray: TSuperArray; virtual;

##### AsObject {#asobject-1 .unnumbered}

[\[superobject.TSuperObject-AsObject\]]{#superobject.TSuperObject-AsObject
label="superobject.TSuperObject-AsObject"}

public function AsObject: TSuperTableString; virtual;

##### AsMethod {#asmethod-1 .unnumbered}

[\[superobject.TSuperObject-AsMethod\]]{#superobject.TSuperObject-AsMethod
label="superobject.TSuperObject-AsMethod"}

public function AsMethod: TSuperMethod; virtual;

##### Clear {#clear-10 .unnumbered}

[\[superobject.TSuperObject-Clear\]]{#superobject.TSuperObject-Clear
label="superobject.TSuperObject-Clear"}

public procedure Clear(all: boolean = false); virtual;

##### Pack {#pack-3 .unnumbered}

[\[superobject.TSuperObject-Pack\]]{#superobject.TSuperObject-Pack
label="superobject.TSuperObject-Pack"}

public procedure Pack(all: boolean = false); virtual;

##### GetN {#getn-3 .unnumbered}

[\[superobject.TSuperObject-GetN\]]{#superobject.TSuperObject-GetN
label="superobject.TSuperObject-GetN"}

public function GetN(const path: SOString): ISuperObject;

##### PutN {#putn-3 .unnumbered}

[\[superobject.TSuperObject-PutN\]]{#superobject.TSuperObject-PutN
label="superobject.TSuperObject-PutN"}

public procedure PutN(const path: SOString; const Value: ISuperObject);

##### ForcePath {#forcepath-1 .unnumbered}

[\[superobject.TSuperObject-ForcePath\]]{#superobject.TSuperObject-ForcePath
label="superobject.TSuperObject-ForcePath"}

public function ForcePath(const path: SOString; dataType: TSuperType =
stObject): ISuperObject;

##### Format {#format-1 .unnumbered}

[\[superobject.TSuperObject-Format\]]{#superobject.TSuperObject-Format
label="superobject.TSuperObject-Format"}

public function Format(const str: SOString; BeginSep: SOChar = '%';
EndSep: SOChar = '%'): SOString;

##### call {#call-2 .unnumbered}

[\[superobject.TSuperObject-call\]]{#superobject.TSuperObject-call
label="superobject.TSuperObject-call"}

public function call(const path: SOString; const param: ISuperObject =
nil): ISuperObject; overload; virtual;

##### call {#call-3 .unnumbered}

[\[superobject.TSuperObject-call\]]{#superobject.TSuperObject-call
label="superobject.TSuperObject-call"}

public function call(const path, param: SOString): ISuperObject;
overload; virtual;

##### Clone {#clone-3 .unnumbered}

[\[superobject.TSuperObject-Clone\]]{#superobject.TSuperObject-Clone
label="superobject.TSuperObject-Clone"}

public function Clone: ISuperObject; virtual;

clone a node

##### Delete {#delete-9 .unnumbered}

[\[superobject.TSuperObject-Delete\]]{#superobject.TSuperObject-Delete
label="superobject.TSuperObject-Delete"}

public function Delete(const path: SOString): ISuperObject;

##### Merge {#merge-3 .unnumbered}

[\[superobject.TSuperObject-Merge\]]{#superobject.TSuperObject-Merge
label="superobject.TSuperObject-Merge"}

public procedure Merge(const obj: ISuperObject; reference: boolean =
false); overload;

merges tow objects of same type, if reference is true then nodes are not
cloned

##### Merge {#merge-4 .unnumbered}

[\[superobject.TSuperObject-Merge\]]{#superobject.TSuperObject-Merge
label="superobject.TSuperObject-Merge"}

public procedure Merge(const str: SOString); overload;

##### Validate {#validate-4 .unnumbered}

[\[superobject.TSuperObject-Validate\]]{#superobject.TSuperObject-Validate
label="superobject.TSuperObject-Validate"}

public function Validate(const rules: SOString; const defs: SOString =
"; callback: TSuperOnValidateError = nil; sender: Pointer = nil):
boolean; overload;

validate methods

##### Validate {#validate-5 .unnumbered}

[\[superobject.TSuperObject-Validate\]]{#superobject.TSuperObject-Validate
label="superobject.TSuperObject-Validate"}

public function Validate(const rules: ISuperObject; const defs:
ISuperObject = nil; callback: TSuperOnValidateError = nil; sender:
Pointer = nil): boolean; overload;

##### Compare {#compare-4 .unnumbered}

[\[superobject.TSuperObject-Compare\]]{#superobject.TSuperObject-Compare
label="superobject.TSuperObject-Compare"}

public function Compare(const obj: ISuperObject): TSuperCompareResult;
overload;

compare

##### Compare {#compare-5 .unnumbered}

[\[superobject.TSuperObject-Compare\]]{#superobject.TSuperObject-Compare
label="superobject.TSuperObject-Compare"}

public function Compare(const str: SOString): TSuperCompareResult;
overload;

##### IsType {#istype-1 .unnumbered}

[\[superobject.TSuperObject-IsType\]]{#superobject.TSuperObject-IsType
label="superobject.TSuperObject-IsType"}

public function IsType(AType: TSuperType): boolean;

the data type

### **TSuperAttribute Class** {#tsuperattribute-class .unnumbered}

### TSuperAttribute Class {#tsuperattribute-class-1 .unnumbered}

[\[superobject.TSuperAttribute\]]{#superobject.TSuperAttribute
label="superobject.TSuperAttribute"}

#### **Hierarchy** {#hierarchy-114 .unnumbered}

TSuperAttribute $>$ TCustomAttribute

#### **Properties** {#properties-32 .unnumbered}

[\[superobject.TSuperAttribute-Name\]]{#superobject.TSuperAttribute-Name
label="superobject.TSuperAttribute-Name"}

public property Name: string read FName;

#### **Methods** {#methods-99 .unnumbered}

##### Create {#create-54 .unnumbered}

[\[superobject.TSuperAttribute-Create\]]{#superobject.TSuperAttribute-Create
label="superobject.TSuperAttribute-Create"}

public constructor Create(const AName: string);

### **SOName Class** {#soname-class .unnumbered}

### SOName Class {#soname-class-1 .unnumbered}

[\[superobject.SOName\]]{#superobject.SOName label="superobject.SOName"}

#### **Hierarchy** {#hierarchy-115 .unnumbered}

SOName $>$

TSuperAttribute

([\[superobject.TSuperAttribute\]](#superobject.TSuperAttribute){reference-type="ref"
reference="superobject.TSuperAttribute"}) $>$ TCustomAttribute

### **SODefault Class** {#sodefault-class .unnumbered}

### SODefault Class {#sodefault-class-1 .unnumbered}

[\[superobject.SODefault\]]{#superobject.SODefault
label="superobject.SODefault"}

#### **Hierarchy** {#hierarchy-116 .unnumbered}

SODefault $>$

TSuperAttribute

([\[superobject.TSuperAttribute\]](#superobject.TSuperAttribute){reference-type="ref"
reference="superobject.TSuperAttribute"}) $>$ TCustomAttribute

### **TSuperRttiContext Class** {#tsuperrtticontext-class .unnumbered}

### TSuperRttiContext Class {#tsuperrtticontext-class-1 .unnumbered}

[\[superobject.TSuperRttiContext\]]{#superobject.TSuperRttiContext
label="superobject.TSuperRttiContext"}

#### **Hierarchy** {#hierarchy-117 .unnumbered}

TSuperRttiContext $>$ TObject

#### **Fields** {#fields-24 .unnumbered}

[\[superobject.TSuperRttiContext-Context\]]{#superobject.TSuperRttiContext-Context
label="superobject.TSuperRttiContext-Context"}

public Context: TRttiContext;

[\[superobject.TSuperRttiContext-SerialFromJson\]]{#superobject.TSuperRttiContext-SerialFromJson
label="superobject.TSuperRttiContext-SerialFromJson"}

public SerialFromJson: TDictionary$<$PTypeInfo, TSerialFromJson$>$;

[\[superobject.TSuperRttiContext-SerialToJson\]]{#superobject.TSuperRttiContext-SerialToJson
label="superobject.TSuperRttiContext-SerialToJson"}

public SerialToJson: TDictionary$<$PTypeInfo, TSerialToJson$>$;

#### **Methods** {#methods-100 .unnumbered}

##### Create {#create-55 .unnumbered}

[\[superobject.TSuperRttiContext-Create\]]{#superobject.TSuperRttiContext-Create
label="superobject.TSuperRttiContext-Create"}

public constructor Create; virtual;

##### Destroy {#destroy-29 .unnumbered}

[\[superobject.TSuperRttiContext-Destroy\]]{#superobject.TSuperRttiContext-Destroy
label="superobject.TSuperRttiContext-Destroy"}

public destructor Destroy; override;

##### FromJson {#fromjson .unnumbered}

[\[superobject.TSuperRttiContext-FromJson\]]{#superobject.TSuperRttiContext-FromJson
label="superobject.TSuperRttiContext-FromJson"}

public function FromJson(TypeInfo: PTypeInfo; const obj: ISuperObject;
var Value: TValue): Boolean; virtual;

##### ToJson {#tojson .unnumbered}

[\[superobject.TSuperRttiContext-ToJson\]]{#superobject.TSuperRttiContext-ToJson
label="superobject.TSuperRttiContext-ToJson"}

public function ToJson(var value: TValue; const index: ISuperObject):
ISuperObject; virtual;

##### AsType {#astype .unnumbered}

[\[superobject.TSuperRttiContext-AsType\]]{#superobject.TSuperRttiContext-AsType
label="superobject.TSuperRttiContext-AsType"}

public function AsType$<$T$>$(const obj: ISuperObject): T;

##### AsJson {#asjson-2 .unnumbered}

[\[superobject.TSuperRttiContext-AsJson\]]{#superobject.TSuperRttiContext-AsJson
label="superobject.TSuperRttiContext-AsJson"}

public function AsJson$<$T$>$(const obj: T; const index: ISuperObject =
nil): ISuperObject;

### **TSuperObjectHelper Class helper for TObject** {#tsuperobjecthelper-class-helper-for-tobject .unnumbered}

### TSuperObjectHelper Class helper for TObject {#tsuperobjecthelper-class-helper-for-tobject-1 .unnumbered}

[\[superobject.TSuperObjectHelper\]]{#superobject.TSuperObjectHelper
label="superobject.TSuperObjectHelper"}

#### **Hierarchy** {#hierarchy-118 .unnumbered}

TSuperObjectHelper $>$ TObject

#### **Methods** {#methods-101 .unnumbered}

##### ToJson {#tojson-1 .unnumbered}

[\[superobject.TSuperObjectHelper-ToJson\]]{#superobject.TSuperObjectHelper-ToJson
label="superobject.TSuperObjectHelper-ToJson"}

public function ToJson(ctx: TSuperRttiContext = nil): ISuperObject;

##### FromJson {#fromjson-1 .unnumbered}

[\[superobject.TSuperObjectHelper-FromJson\]]{#superobject.TSuperObjectHelper-FromJson
label="superobject.TSuperObjectHelper-FromJson"}

public constructor FromJson(const obj: ISuperObject; ctx:
TSuperRttiContext = nil); overload;

##### FromJson {#fromjson-2 .unnumbered}

[\[superobject.TSuperObjectHelper-FromJson\]]{#superobject.TSuperObjectHelper-FromJson
label="superobject.TSuperObjectHelper-FromJson"}

public constructor FromJson(const str: string; ctx: TSuperRttiContext =
nil); overload;

### **TSuperObjectIter Record** {#tsuperobjectiter-record .unnumbered}

### TSuperObjectIter Record {#tsuperobjectiter-record-1 .unnumbered}

[\[superobject.TSuperObjectIter\]]{#superobject.TSuperObjectIter
label="superobject.TSuperObjectIter"}

#### **Fields** {#fields-25 .unnumbered}

[\[superobject.TSuperObjectIter-key\]]{#superobject.TSuperObjectIter-key
label="superobject.TSuperObjectIter-key"}

key: SOString;

[\[superobject.TSuperObjectIter-val\]]{#superobject.TSuperObjectIter-val
label="superobject.TSuperObjectIter-val"}

val: ISuperObject;

[\[superobject.TSuperObjectIter-Ite\]]{#superobject.TSuperObjectIter-Ite
label="superobject.TSuperObjectIter-Ite"}

Ite: TSuperAvlIterator;

Functions and Procedures
------------------------

### **ObjectIsError** {#objectiserror .unnumbered}

### ObjectIsError {#objectiserror-1 .unnumbered}

[\[superobject-ObjectIsError\]]{#superobject-ObjectIsError
label="superobject-ObjectIsError"}

function ObjectIsError(obj: TSuperObject): boolean;

### **ObjectIsType** {#objectistype .unnumbered}

### ObjectIsType {#objectistype-1 .unnumbered}

[\[superobject-ObjectIsType\]]{#superobject-ObjectIsType
label="superobject-ObjectIsType"}

function ObjectIsType(const obj: ISuperObject; typ: TSuperType):
boolean;

### **ObjectGetType** {#objectgettype .unnumbered}

### ObjectGetType {#objectgettype-1 .unnumbered}

[\[superobject-ObjectGetType\]]{#superobject-ObjectGetType
label="superobject-ObjectGetType"}

function ObjectGetType(const obj: ISuperObject): TSuperType;

### **ObjectIsNull** {#objectisnull .unnumbered}

### ObjectIsNull {#objectisnull-1 .unnumbered}

[\[superobject-ObjectIsNull\]]{#superobject-ObjectIsNull
label="superobject-ObjectIsNull"}

function ObjectIsNull(const obj: ISuperObject): Boolean;

### **ObjectFindFirst** {#objectfindfirst .unnumbered}

### ObjectFindFirst {#objectfindfirst-1 .unnumbered}

[\[superobject-ObjectFindFirst\]]{#superobject-ObjectFindFirst
label="superobject-ObjectFindFirst"}

function ObjectFindFirst(const obj: ISuperObject; var F:
TSuperObjectIter): boolean;

### **ObjectFindNext** {#objectfindnext .unnumbered}

### ObjectFindNext {#objectfindnext-1 .unnumbered}

[\[superobject-ObjectFindNext\]]{#superobject-ObjectFindNext
label="superobject-ObjectFindNext"}

function ObjectFindNext(var F: TSuperObjectIter): boolean;

### **ObjectFindClose** {#objectfindclose .unnumbered}

### ObjectFindClose {#objectfindclose-1 .unnumbered}

[\[superobject-ObjectFindClose\]]{#superobject-ObjectFindClose
label="superobject-ObjectFindClose"}

procedure ObjectFindClose(var F: TSuperObjectIter);

### **SO** {#so .unnumbered}

### SO {#so-1 .unnumbered}

[\[superobject-SO\]]{#superobject-SO label="superobject-SO"}

function SO(const s: SOString = '{}'): ISuperObject; overload;

### **SO** {#so-2 .unnumbered}

### SO {#so-3 .unnumbered}

[\[superobject-SO\]]{#superobject-SO label="superobject-SO"}

function SO(const value: Variant): ISuperObject; overload;

### **SO** {#so-4 .unnumbered}

### SO {#so-5 .unnumbered}

[\[superobject-SO\]]{#superobject-SO label="superobject-SO"}

function SO(const Args: array of const): ISuperObject; overload;

### **SA** {#sa .unnumbered}

### SA {#sa-1 .unnumbered}

[\[superobject-SA\]]{#superobject-SA label="superobject-SA"}

function SA(const Args: array of const): ISuperObject; overload;

### **TryObjectToDate** {#tryobjecttodate .unnumbered}

### TryObjectToDate {#tryobjecttodate-1 .unnumbered}

[\[superobject-TryObjectToDate\]]{#superobject-TryObjectToDate
label="superobject-TryObjectToDate"}

function TryObjectToDate(const obj: ISuperObject; var dt: TDateTime):
Boolean;

### **UUIDToString** {#uuidtostring .unnumbered}

### UUIDToString {#uuidtostring-1 .unnumbered}

[\[superobject-UUIDToString\]]{#superobject-UUIDToString
label="superobject-UUIDToString"}

function UUIDToString(const g: TGUID): SOString;

### **StringToUUID** {#stringtouuid .unnumbered}

### StringToUUID {#stringtouuid-1 .unnumbered}

[\[superobject-StringToUUID\]]{#superobject-StringToUUID
label="superobject-StringToUUID"}

function StringToUUID(const str: SOString; var g: TGUID): Boolean;

### **TrySOInvoke** {#trysoinvoke .unnumbered}

### TrySOInvoke {#trysoinvoke-1 .unnumbered}

[\[superobject-TrySOInvoke\]]{#superobject-TrySOInvoke
label="superobject-TrySOInvoke"}

function TrySOInvoke(var ctx: TSuperRttiContext; const obj: TValue;
const method: string; const params: ISuperObject; var Return:
ISuperObject): TSuperInvokeResult; overload;

other error

### **SOInvoke** {#soinvoke .unnumbered}

### SOInvoke {#soinvoke-1 .unnumbered}

[\[superobject-SOInvoke\]]{#superobject-SOInvoke
label="superobject-SOInvoke"}

function SOInvoke(const obj: TValue; const method: string; const params:
ISuperObject; ctx: TSuperRttiContext = nil): ISuperObject; overload;

### **SOInvoke** {#soinvoke-2 .unnumbered}

### SOInvoke {#soinvoke-3 .unnumbered}

[\[superobject-SOInvoke\]]{#superobject-SOInvoke
label="superobject-SOInvoke"}

function SOInvoke(const obj: TValue; const method: string; const params:
string; ctx: TSuperRttiContext = nil): ISuperObject; overload;

Types
-----

### **TSuperMethod** {#tsupermethod .unnumbered}

### TSuperMethod {#tsupermethod-1 .unnumbered}

[\[superobject-TSuperMethod\]]{#superobject-TSuperMethod
label="superobject-TSuperMethod"}

TSuperMethod = procedure(const This, Params: ISuperObject; var Result:
ISuperObject);

AVL Tree \* This is a \"special\" autobalanced AVL tree \* It use a hash
value for fast compare

### **TSuperAvlBitArray** {#tsuperavlbitarray .unnumbered}

### TSuperAvlBitArray {#tsuperavlbitarray-1 .unnumbered}

[\[superobject-TSuperAvlBitArray\]]{#superobject-TSuperAvlBitArray
label="superobject-TSuperAvlBitArray"}

TSuperAvlBitArray = set of 0..SUPER\_AVL\_MAX\_DEPTH - 1;

### **TSuperAvlSearchType** {#tsuperavlsearchtype .unnumbered}

### TSuperAvlSearchType {#tsuperavlsearchtype-1 .unnumbered}

[\[superobject-TSuperAvlSearchType\]]{#superobject-TSuperAvlSearchType
label="superobject-TSuperAvlSearchType"}

TSuperAvlSearchType = (\...);

`stEQual`

:   [\[superobject-stEQual\]]{#superobject-stEQual
    label="superobject-stEQual"}

`stLess`

:   [\[superobject-stLess\]]{#superobject-stLess
    label="superobject-stLess"}

`stGreater`

:   [\[superobject-stGreater\]]{#superobject-stGreater
    label="superobject-stGreater"}

### **TSuperAvlSearchTypes** {#tsuperavlsearchtypes .unnumbered}

### TSuperAvlSearchTypes {#tsuperavlsearchtypes-1 .unnumbered}

[\[superobject-TSuperAvlSearchTypes\]]{#superobject-TSuperAvlSearchTypes
label="superobject-TSuperAvlSearchTypes"}

TSuperAvlSearchTypes = set of TSuperAvlSearchType;

### **TSuperObjectArray** {#tsuperobjectarray .unnumbered}

### TSuperObjectArray {#tsuperobjectarray-1 .unnumbered}

[\[superobject-TSuperObjectArray\]]{#superobject-TSuperObjectArray
label="superobject-TSuperObjectArray"}

TSuperObjectArray = array\[0..(high(Integer) div
sizeof(TSuperObject))-1\] of ISuperObject;

### **PSuperObjectArray** {#psuperobjectarray .unnumbered}

### PSuperObjectArray {#psuperobjectarray-1 .unnumbered}

[\[superobject-PSuperObjectArray\]]{#superobject-PSuperObjectArray
label="superobject-PSuperObjectArray"}

PSuperObjectArray = \^TSuperObjectArray;

### **TSuperTokenizerError** {#tsupertokenizererror .unnumbered}

### TSuperTokenizerError {#tsupertokenizererror-1 .unnumbered}

[\[superobject-TSuperTokenizerError\]]{#superobject-TSuperTokenizerError
label="superobject-TSuperTokenizerError"}

TSuperTokenizerError = (\...);

`teSuccess`

:   [\[superobject-teSuccess\]]{#superobject-teSuccess
    label="superobject-teSuccess"}

`teContinue`

:   [\[superobject-teContinue\]]{#superobject-teContinue
    label="superobject-teContinue"}

`teDepth`

:   [\[superobject-teDepth\]]{#superobject-teDepth
    label="superobject-teDepth"}

`teParseEof`

:   [\[superobject-teParseEof\]]{#superobject-teParseEof
    label="superobject-teParseEof"}

`teParseUnexpected`

:   [\[superobject-teParseUnexpected\]]{#superobject-teParseUnexpected
    label="superobject-teParseUnexpected"}

`teParseNull`

:   [\[superobject-teParseNull\]]{#superobject-teParseNull
    label="superobject-teParseNull"}

`teParseBoolean`

:   [\[superobject-teParseBoolean\]]{#superobject-teParseBoolean
    label="superobject-teParseBoolean"}

`teParseNumber`

:   [\[superobject-teParseNumber\]]{#superobject-teParseNumber
    label="superobject-teParseNumber"}

`teParseArray`

:   [\[superobject-teParseArray\]]{#superobject-teParseArray
    label="superobject-teParseArray"}

`teParseObjectKeyName`

:   [\[superobject-teParseObjectKeyName\]]{#superobject-teParseObjectKeyName
    label="superobject-teParseObjectKeyName"}

`teParseObjectKeySep`

:   [\[superobject-teParseObjectKeySep\]]{#superobject-teParseObjectKeySep
    label="superobject-teParseObjectKeySep"}

`teParseObjectValueSep`

:   [\[superobject-teParseObjectValueSep\]]{#superobject-teParseObjectValueSep
    label="superobject-teParseObjectValueSep"}

`teParseString`

:   [\[superobject-teParseString\]]{#superobject-teParseString
    label="superobject-teParseString"}

`teParseComment`

:   [\[superobject-teParseComment\]]{#superobject-teParseComment
    label="superobject-teParseComment"}

`teEvalObject`

:   [\[superobject-teEvalObject\]]{#superobject-teEvalObject
    label="superobject-teEvalObject"}

`teEvalArray`

:   [\[superobject-teEvalArray\]]{#superobject-teEvalArray
    label="superobject-teEvalArray"}

`teEvalMethod`

:   [\[superobject-teEvalMethod\]]{#superobject-teEvalMethod
    label="superobject-teEvalMethod"}

`teEvalInt`

:   [\[superobject-teEvalInt\]]{#superobject-teEvalInt
    label="superobject-teEvalInt"}

### **TSuperTokenerState** {#tsupertokenerstate .unnumbered}

### TSuperTokenerState {#tsupertokenerstate-1 .unnumbered}

[\[superobject-TSuperTokenerState\]]{#superobject-TSuperTokenerState
label="superobject-TSuperTokenerState"}

TSuperTokenerState = (\...);

`tsEatws`

:   [\[superobject-tsEatws\]]{#superobject-tsEatws
    label="superobject-tsEatws"}

`tsStart`

:   [\[superobject-tsStart\]]{#superobject-tsStart
    label="superobject-tsStart"}

`tsFinish`

:   [\[superobject-tsFinish\]]{#superobject-tsFinish
    label="superobject-tsFinish"}

`tsNull`

:   [\[superobject-tsNull\]]{#superobject-tsNull
    label="superobject-tsNull"}

`tsCommentStart`

:   [\[superobject-tsCommentStart\]]{#superobject-tsCommentStart
    label="superobject-tsCommentStart"}

`tsComment`

:   [\[superobject-tsComment\]]{#superobject-tsComment
    label="superobject-tsComment"}

`tsCommentEol`

:   [\[superobject-tsCommentEol\]]{#superobject-tsCommentEol
    label="superobject-tsCommentEol"}

`tsCommentEnd`

:   [\[superobject-tsCommentEnd\]]{#superobject-tsCommentEnd
    label="superobject-tsCommentEnd"}

`tsString`

:   [\[superobject-tsString\]]{#superobject-tsString
    label="superobject-tsString"}

`tsStringEscape`

:   [\[superobject-tsStringEscape\]]{#superobject-tsStringEscape
    label="superobject-tsStringEscape"}

`tsIdentifier`

:   [\[superobject-tsIdentifier\]]{#superobject-tsIdentifier
    label="superobject-tsIdentifier"}

`tsEscapeUnicode`

:   [\[superobject-tsEscapeUnicode\]]{#superobject-tsEscapeUnicode
    label="superobject-tsEscapeUnicode"}

`tsEscapeHexadecimal`

:   [\[superobject-tsEscapeHexadecimal\]]{#superobject-tsEscapeHexadecimal
    label="superobject-tsEscapeHexadecimal"}

`tsBoolean`

:   [\[superobject-tsBoolean\]]{#superobject-tsBoolean
    label="superobject-tsBoolean"}

`tsNumber`

:   [\[superobject-tsNumber\]]{#superobject-tsNumber
    label="superobject-tsNumber"}

`tsArray`

:   [\[superobject-tsArray\]]{#superobject-tsArray
    label="superobject-tsArray"}

`tsArrayAdd`

:   [\[superobject-tsArrayAdd\]]{#superobject-tsArrayAdd
    label="superobject-tsArrayAdd"}

`tsArraySep`

:   [\[superobject-tsArraySep\]]{#superobject-tsArraySep
    label="superobject-tsArraySep"}

`tsObjectFieldStart`

:   [\[superobject-tsObjectFieldStart\]]{#superobject-tsObjectFieldStart
    label="superobject-tsObjectFieldStart"}

`tsObjectField`

:   [\[superobject-tsObjectField\]]{#superobject-tsObjectField
    label="superobject-tsObjectField"}

`tsObjectUnquotedField`

:   [\[superobject-tsObjectUnquotedField\]]{#superobject-tsObjectUnquotedField
    label="superobject-tsObjectUnquotedField"}

`tsObjectFieldEnd`

:   [\[superobject-tsObjectFieldEnd\]]{#superobject-tsObjectFieldEnd
    label="superobject-tsObjectFieldEnd"}

`tsObjectValue`

:   [\[superobject-tsObjectValue\]]{#superobject-tsObjectValue
    label="superobject-tsObjectValue"}

`tsObjectValueAdd`

:   [\[superobject-tsObjectValueAdd\]]{#superobject-tsObjectValueAdd
    label="superobject-tsObjectValueAdd"}

`tsObjectSep`

:   [\[superobject-tsObjectSep\]]{#superobject-tsObjectSep
    label="superobject-tsObjectSep"}

`tsEvalProperty`

:   [\[superobject-tsEvalProperty\]]{#superobject-tsEvalProperty
    label="superobject-tsEvalProperty"}

`tsEvalArray`

:   [\[superobject-tsEvalArray\]]{#superobject-tsEvalArray
    label="superobject-tsEvalArray"}

`tsEvalMethod`

:   [\[superobject-tsEvalMethod\]]{#superobject-tsEvalMethod
    label="superobject-tsEvalMethod"}

`tsParamValue`

:   [\[superobject-tsParamValue\]]{#superobject-tsParamValue
    label="superobject-tsParamValue"}

`tsParamPut`

:   [\[superobject-tsParamPut\]]{#superobject-tsParamPut
    label="superobject-tsParamPut"}

`tsMethodValue`

:   [\[superobject-tsMethodValue\]]{#superobject-tsMethodValue
    label="superobject-tsMethodValue"}

`tsMethodPut`

:   [\[superobject-tsMethodPut\]]{#superobject-tsMethodPut
    label="superobject-tsMethodPut"}

### **PSuperTokenerSrec** {#psupertokenersrec .unnumbered}

### PSuperTokenerSrec {#psupertokenersrec-1 .unnumbered}

[\[superobject-PSuperTokenerSrec\]]{#superobject-PSuperTokenerSrec
label="superobject-PSuperTokenerSrec"}

PSuperTokenerSrec = \^TSuperTokenerSrec;

### **TSuperType** {#tsupertype .unnumbered}

### TSuperType {#tsupertype-1 .unnumbered}

[\[superobject-TSuperType\]]{#superobject-TSuperType
label="superobject-TSuperType"}

TSuperType = (\...);

supported object types

`stNull`

:   [\[superobject-stNull\]]{#superobject-stNull
    label="superobject-stNull"}

`stBoolean`

:   [\[superobject-stBoolean\]]{#superobject-stBoolean
    label="superobject-stBoolean"}

`stDouble`

:   [\[superobject-stDouble\]]{#superobject-stDouble
    label="superobject-stDouble"}

`stCurrency`

:   [\[superobject-stCurrency\]]{#superobject-stCurrency
    label="superobject-stCurrency"}

`stInt`

:   [\[superobject-stInt\]]{#superobject-stInt
    label="superobject-stInt"}

`stObject`

:   [\[superobject-stObject\]]{#superobject-stObject
    label="superobject-stObject"}

`stArray`

:   [\[superobject-stArray\]]{#superobject-stArray
    label="superobject-stArray"}

`stString`

:   [\[superobject-stString\]]{#superobject-stString
    label="superobject-stString"}

`stMethod`

:   [\[superobject-stMethod\]]{#superobject-stMethod
    label="superobject-stMethod"}

### **TSuperValidateError** {#tsupervalidateerror .unnumbered}

### TSuperValidateError {#tsupervalidateerror-1 .unnumbered}

[\[superobject-TSuperValidateError\]]{#superobject-TSuperValidateError
label="superobject-TSuperValidateError"}

TSuperValidateError = (\...);

`veRuleMalformated`

:   [\[superobject-veRuleMalformated\]]{#superobject-veRuleMalformated
    label="superobject-veRuleMalformated"}

`veFieldIsRequired`

:   [\[superobject-veFieldIsRequired\]]{#superobject-veFieldIsRequired
    label="superobject-veFieldIsRequired"}

`veInvalidDataType`

:   [\[superobject-veInvalidDataType\]]{#superobject-veInvalidDataType
    label="superobject-veInvalidDataType"}

`veFieldNotFound`

:   [\[superobject-veFieldNotFound\]]{#superobject-veFieldNotFound
    label="superobject-veFieldNotFound"}

`veUnexpectedField`

:   [\[superobject-veUnexpectedField\]]{#superobject-veUnexpectedField
    label="superobject-veUnexpectedField"}

`veDuplicateEntry`

:   [\[superobject-veDuplicateEntry\]]{#superobject-veDuplicateEntry
    label="superobject-veDuplicateEntry"}

`veValueNotInEnum`

:   [\[superobject-veValueNotInEnum\]]{#superobject-veValueNotInEnum
    label="superobject-veValueNotInEnum"}

`veInvalidLength`

:   [\[superobject-veInvalidLength\]]{#superobject-veInvalidLength
    label="superobject-veInvalidLength"}

`veInvalidRange`

:   [\[superobject-veInvalidRange\]]{#superobject-veInvalidRange
    label="superobject-veInvalidRange"}

### **TSuperFindOption** {#tsuperfindoption .unnumbered}

### TSuperFindOption {#tsuperfindoption-1 .unnumbered}

[\[superobject-TSuperFindOption\]]{#superobject-TSuperFindOption
label="superobject-TSuperFindOption"}

TSuperFindOption = (\...);

`foCreatePath`

:   [\[superobject-foCreatePath\]]{#superobject-foCreatePath
    label="superobject-foCreatePath"}

`foPutValue`

:   [\[superobject-foPutValue\]]{#superobject-foPutValue
    label="superobject-foPutValue"}

`foDelete`

:   [\[superobject-foDelete\]]{#superobject-foDelete
    label="superobject-foDelete"}

`foCallMethod`

:   [\[superobject-foCallMethod\]]{#superobject-foCallMethod
    label="superobject-foCallMethod"}

### **TSuperFindOptions** {#tsuperfindoptions .unnumbered}

### TSuperFindOptions {#tsuperfindoptions-1 .unnumbered}

[\[superobject-TSuperFindOptions\]]{#superobject-TSuperFindOptions
label="superobject-TSuperFindOptions"}

TSuperFindOptions = set of TSuperFindOption;

### **TSuperCompareResult** {#tsupercompareresult .unnumbered}

### TSuperCompareResult {#tsupercompareresult-1 .unnumbered}

[\[superobject-TSuperCompareResult\]]{#superobject-TSuperCompareResult
label="superobject-TSuperCompareResult"}

TSuperCompareResult = (\...);

`cpLess`

:   [\[superobject-cpLess\]]{#superobject-cpLess
    label="superobject-cpLess"}

`cpEqu`

:   [\[superobject-cpEqu\]]{#superobject-cpEqu
    label="superobject-cpEqu"}

`cpGreat`

:   [\[superobject-cpGreat\]]{#superobject-cpGreat
    label="superobject-cpGreat"}

`cpError`

:   [\[superobject-cpError\]]{#superobject-cpError
    label="superobject-cpError"}

### **TSuperOnValidateError** {#tsuperonvalidateerror .unnumbered}

### TSuperOnValidateError {#tsuperonvalidateerror-1 .unnumbered}

[\[superobject-TSuperOnValidateError\]]{#superobject-TSuperOnValidateError
label="superobject-TSuperOnValidateError"}

TSuperOnValidateError = procedure(sender: Pointer; error:
TSuperValidateError; const objpath: SOString);

### **TSerialFromJson** {#tserialfromjson .unnumbered}

### TSerialFromJson {#tserialfromjson-1 .unnumbered}

[\[superobject-TSerialFromJson\]]{#superobject-TSerialFromJson
label="superobject-TSerialFromJson"}

TSerialFromJson = function(ctx: TSuperRttiContext; const obj:
ISuperObject; var Value: TValue): Boolean;

### **TSerialToJson** {#tserialtojson .unnumbered}

### TSerialToJson {#tserialtojson-1 .unnumbered}

[\[superobject-TSerialToJson\]]{#superobject-TSerialToJson
label="superobject-TSerialToJson"}

TSerialToJson = function(ctx: TSuperRttiContext; var value: TValue;
const index: ISuperObject): ISuperObject;

### **TSuperInvokeResult** {#tsuperinvokeresult .unnumbered}

### TSuperInvokeResult {#tsuperinvokeresult-1 .unnumbered}

[\[superobject-TSuperInvokeResult\]]{#superobject-TSuperInvokeResult
label="superobject-TSuperInvokeResult"}

TSuperInvokeResult = (\...);

`irSuccess`

:   [\[superobject-irSuccess\]]{#superobject-irSuccess
    label="superobject-irSuccess"}

`irMethothodError`

:   [\[superobject-irMethothodError\]]{#superobject-irMethothodError
    label="superobject-irMethothodError"}

`irParamError`

:   [\[superobject-irParamError\]]{#superobject-irParamError
    label="superobject-irParamError"} method don't exist

`irError`

:   [\[superobject-irError\]]{#superobject-irError
    label="superobject-irError"} invalid parametters

Constants
---------

### **SUPER\_ARRAY\_LIST\_DEFAULT\_SIZE** {#super_array_list_default_size .unnumbered}

### SUPER\_ARRAY\_LIST\_DEFAULT\_SIZE {#super_array_list_default_size-1 .unnumbered}

[\[superobject-SUPER\_ARRAY\_LIST\_DEFAULT\_SIZE\]]{#superobject-SUPER_ARRAY_LIST_DEFAULT_SIZE
label="superobject-SUPER_ARRAY_LIST_DEFAULT_SIZE"}

SUPER\_ARRAY\_LIST\_DEFAULT\_SIZE = 32;

### **SUPER\_TOKENER\_MAX\_DEPTH** {#super_tokener_max_depth .unnumbered}

### SUPER\_TOKENER\_MAX\_DEPTH {#super_tokener_max_depth-1 .unnumbered}

[\[superobject-SUPER\_TOKENER\_MAX\_DEPTH\]]{#superobject-SUPER_TOKENER_MAX_DEPTH
label="superobject-SUPER_TOKENER_MAX_DEPTH"}

SUPER\_TOKENER\_MAX\_DEPTH = 32;

### **SUPER\_AVL\_MAX\_DEPTH** {#super_avl_max_depth .unnumbered}

### SUPER\_AVL\_MAX\_DEPTH {#super_avl_max_depth-1 .unnumbered}

[\[superobject-SUPER\_AVL\_MAX\_DEPTH\]]{#superobject-SUPER_AVL_MAX_DEPTH
label="superobject-SUPER_AVL_MAX_DEPTH"}

SUPER\_AVL\_MAX\_DEPTH = sizeof(longint) \* 8;

### **SUPER\_AVL\_MASK\_HIGH\_BIT** {#super_avl_mask_high_bit .unnumbered}

### SUPER\_AVL\_MASK\_HIGH\_BIT {#super_avl_mask_high_bit-1 .unnumbered}

[\[superobject-SUPER\_AVL\_MASK\_HIGH\_BIT\]]{#superobject-SUPER_AVL_MASK_HIGH_BIT
label="superobject-SUPER_AVL_MASK_HIGH_BIT"}

SUPER\_AVL\_MASK\_HIGH\_BIT = not ((not longword(0)) shr 1);

Unit supertypes {#supertypes}
===============

Types
-----

### **SuperInt** {#superint .unnumbered}

### SuperInt {#superint-1 .unnumbered}

[\[supertypes-SuperInt\]]{#supertypes-SuperInt
label="supertypes-SuperInt"}

SuperInt = Int64;

### **SOChar** {#sochar .unnumbered}

### SOChar {#sochar-1 .unnumbered}

[\[supertypes-SOChar\]]{#supertypes-SOChar label="supertypes-SOChar"}

SOChar = WideChar;

### **SOIChar** {#soichar .unnumbered}

### SOIChar {#soichar-1 .unnumbered}

[\[supertypes-SOIChar\]]{#supertypes-SOIChar label="supertypes-SOIChar"}

SOIChar = Word;

### **PSOChar** {#psochar .unnumbered}

### PSOChar {#psochar-1 .unnumbered}

[\[supertypes-PSOChar\]]{#supertypes-PSOChar label="supertypes-PSOChar"}

PSOChar = PWideChar;

### **SOString** {#sostring .unnumbered}

### SOString {#sostring-1 .unnumbered}

[\[supertypes-SOString\]]{#supertypes-SOString
label="supertypes-SOString"}

SOString = UnicodeString;

Unit superxmlparser {#superxmlparser}
===================

Description
-----------

\* Super Object Toolkit \* \* Usage allowed under the restrictions of
the Lesser GNU General Public License \* or alternatively the
restrictions of the Mozilla Public License 1.1 \* \* Software
distributed under the License is distributed on an \"AS IS\" basis, \*
WITHOUT WARRANTY OF ANY KIND, either express or implied. See the License
for \* the specific language governing rights and limitations under the
License. \* \* Embarcadero Technologies Inc is not permitted to use or
redistribute \* this source code without explicit permission. \* \* Unit
owner : Henri Gourvest $<$hgourvest\@gmail.com$>$ \* Web site :
<http://www.progdigy.com>

Overview
--------

`XMLParseString`

:   

`XMLParseStream`

:   

`XMLParseFile`

:   

Functions and Procedures
------------------------

### **XMLParseString** {#xmlparsestring .unnumbered}

### XMLParseString {#xmlparsestring-1 .unnumbered}

[\[superxmlparser-XMLParseString\]]{#superxmlparser-XMLParseString
label="superxmlparser-XMLParseString"}

function XMLParseString(const data: SOString; pack: Boolean = false;
onpi: TOnProcessingInstruction = nil): ISuperObject;

### **XMLParseStream** {#xmlparsestream .unnumbered}

### XMLParseStream {#xmlparsestream-1 .unnumbered}

[\[superxmlparser-XMLParseStream\]]{#superxmlparser-XMLParseStream
label="superxmlparser-XMLParseStream"}

function XMLParseStream(stream: TStream; pack: Boolean = false; onpi:
TOnProcessingInstruction = nil): ISuperObject;

### **XMLParseFile** {#xmlparsefile .unnumbered}

### XMLParseFile {#xmlparsefile-1 .unnumbered}

[\[superxmlparser-XMLParseFile\]]{#superxmlparser-XMLParseFile
label="superxmlparser-XMLParseFile"}

function XMLParseFile(const FileName: string; pack: Boolean = false;
onpi: TOnProcessingInstruction = nil): ISuperObject;

Types
-----

### **TOnProcessingInstruction** {#tonprocessinginstruction .unnumbered}

### TOnProcessingInstruction {#tonprocessinginstruction-1 .unnumbered}

[\[superxmlparser-TOnProcessingInstruction\]]{#superxmlparser-TOnProcessingInstruction
label="superxmlparser-TOnProcessingInstruction"}

TOnProcessingInstruction = procedure(const PI, PIParent: ISuperObject);

Constants
---------

### **xmlname** {#xmlname .unnumbered}

### xmlname {#xmlname-1 .unnumbered}

[\[superxmlparser-xmlname\]]{#superxmlparser-xmlname
label="superxmlparser-xmlname"}

xmlname = '\#name';

### **xmlattributes** {#xmlattributes .unnumbered}

### xmlattributes {#xmlattributes-1 .unnumbered}

[\[superxmlparser-xmlattributes\]]{#superxmlparser-xmlattributes
label="superxmlparser-xmlattributes"}

xmlattributes = '\#attributes';

### **xmlchildren** {#xmlchildren .unnumbered}

### xmlchildren {#xmlchildren-1 .unnumbered}

[\[superxmlparser-xmlchildren\]]{#superxmlparser-xmlchildren
label="superxmlparser-xmlchildren"}

xmlchildren = '\#children';

### **xmltext** {#xmltext .unnumbered}

### xmltext {#xmltext-1 .unnumbered}

[\[superxmlparser-xmltext\]]{#superxmlparser-xmltext
label="superxmlparser-xmltext"}

xmltext = '\#text';

### **dtdname** {#dtdname .unnumbered}

### dtdname {#dtdname-1 .unnumbered}

[\[superxmlparser-dtdname\]]{#superxmlparser-dtdname
label="superxmlparser-dtdname"}

dtdname = '\#name';

### **dtdPubidLiteral** {#dtdpubidliteral .unnumbered}

### dtdPubidLiteral {#dtdpubidliteral-1 .unnumbered}

[\[superxmlparser-dtdPubidLiteral\]]{#superxmlparser-dtdPubidLiteral
label="superxmlparser-dtdPubidLiteral"}

dtdPubidLiteral = '\#pubidliteral';

### **dtdSystemLiteral** {#dtdsystemliteral .unnumbered}

### dtdSystemLiteral {#dtdsystemliteral-1 .unnumbered}

[\[superxmlparser-dtdSystemLiteral\]]{#superxmlparser-dtdSystemLiteral
label="superxmlparser-dtdSystemLiteral"}

dtdSystemLiteral = '\#systemliteral';
