this is SchoolController
<?php
namespace App\Http\Controllers;
use App\Exports\InvalidSchoolExport;
use App\Imports\SchoolImport;
use App\Models\Country;
use App\Models\District;
use App\Models\Province;
use App\Models\School;
use App\Models\Jamiat\Tazkira;
use App\Models\User;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Auth;
use Illuminate\Support\Facades\Validator;
use Illuminate\Validation\Rule;
use Maatwebsite\Excel\Facades\Excel;
use Spatie\Permission\Models\Permission;
class SchoolController extends Controller
{
    /**
     * Display a listing of the resource.
     */
    public function index(Request $request)
    {

        $schools = School::when($request->filter_name, function ($query) use ($request) {
            $query->where('name', 'like', '%' . $request->filter_name . '%');
        })
            ->when($request->filter_country_id, function ($query) use ($request) {
                $query->whereHas('province', function ($q) use ($request) {
                    $q->where('country_id', $request->filter_country_id);
                });
            })
            ->when($request->filter_province_id, function ($query) use ($request) {
                $query->whereHas('province', function ($q) use ($request) {
                    $q->where('province_id', $request->filter_province_id);
                });
            })
            ->when($request->filter_district_id, function ($query) use ($request) {
                $query->where('district_id', $request->filter_district_id);
            })
            ->when($request->filter_village, function ($query) use ($request) {
                $query->where('village', 'like', '%' . $request->filter_village . '%');
            })
            ->when($request->filter_address_type_id, function ($query) use ($request) {
                $query->where('address_type_id',  $request->filter_address_type_id);
            })
            ->when($request->filter_grades, function($query) use($request) {
                $query->whereHas('grades',function($query) use($request){
                    $query->whereIn('grades.id',$request->filter_grades);
                });
            })
            ->with('grades', 'province', 'district')
            ->orderBy('province_id')
            ->orderBy('name')
            ->paginate($request->perPage);
            $nic_types = [
                (object)[
                    'value' => 'paper',
                    'text' => __('jamiat.paper_nic')
                ],
                (object)[
                    'value' => 'electric',
                    'text' => __('jamiat.electric_nic')
                ],
            ];
        return view('school.index', compact('schools', 'nic_types'));
            //   return view('school.index', [
            //     'schools' => $schools,
            //     'nic_types' => $nic_types
            // ]);
    }
    /**
     * Show the form for creating a new resource.
     */
    public function create()
    {
        //
    }
    /**
     * Store a newly created resource in storage.
     */
public function store(Request $request)
{
    $request->validate([
        'address_type_id'        => 'required|in:1,2',
        'category_type_id'       => 'nullable|in:1,2',
        'name'                   => 'required|string|max:255|unique:schools,name',
        'reg_no'                 => 'required|string|max:255',
        'establish_year'         => 'required|string|max:255',
        'register_year'          => 'required|string|max:255',

        // Grades
        'grades'                 => 'required|array|min:1',

        // Supervisor
        'supervisor_name'        => 'required|string|max:255',
        'supervisor_father_name' => 'required|string|max:255',
        'tazkira_type'           => 'required|string',
        'tazkira_no'             => 'required|integer',
        'supervisor_phone'       => 'required|string|max:50',

        // Address
        'district_id'            => 'required|integer',
        'province_id'            => 'required|integer',
        'country_id'             => 'required_if:address_type_id,2|nullable|integer',

        'village'                => 'nullable|string|max:255',
        'details'                => 'nullable|string',
    ]);

    // ✔ Determine correct country
    $country_id = ($request->address_type_id == 1)
        ? Country::where('name', 'افغانستان')->value('id')
        : $request->country_id;

    // ✔ First create tazkira
    $tazkira = Tazkira::create([
        'type' => $request->tazkira_type,
        'tazkira_no' => $request->tazkira_no,
    ]);

    // ✔ Now create school
    $school = School::create([
        'address_type_id'        => $request->address_type_id,
        'category_type_id'       => $request->category_type_id,
        'name'                   => $request->name,
        'reg_no'                 => $request->reg_no,
        'establish_year'         => $request->establish_year,
        'register_year'          => $request->register_year,

        'supervisor_name'        => $request->supervisor_name,
        'supervisor_father_name' => $request->supervisor_father_name,

        //'tazkira_id'             => $request->tazkira_no,
        'supervisor_phone'       => $request->supervisor_phone,
        'country_id'             => $country_id,
        'province_id'            => $request->province_id,
        'district_id'            => $request->district_id,
        'village'                => $request->village,
        'details'                => $request->details,


         'tazkira_id' => $tazkira->id,
    ]);

    $school->grades()->attach($request->grades);

    return redirect()->back()->with("msg", __('messages.record_submitted'));
}

    /**
     * Display the specified resource.
     */
    public function show(School $school)
    {
       //
    }

    /**
     * Show the form for editing the specified resource.
     */
    public function edit($locale, School $school)
    {
        if (!Auth::user()->can('schools.edit')) {
            abort(403, 'Unauthorized action.');
        }
        $countries = Country::get();
        $provinces = Province::where('country_id', $school->district->province->country_id)->get();
        $districts = District::where('province_id', $school->district->province_id)->get();
        // return view('school.edit', compact('school'), compact('countries', 'provinces', 'districts'));

    }

    /**
     * Update the specified resource in storage.
     */
    public function update($locale, Request $request, School $school)
    {
        $request->validate([
            'address_type_id' => 'required',
            'district_id' => 'required',
            'name' => [
                'required',
                'string',
                'max:255',
                Rule::unique('schools')->ignore($school->id),
            ],
            'province_id' => 'required',
            'country_id' => $request->address_type_id == 2 ? 'required' : 'nullable',
            'village' => 'nullable|string',
            'details' => 'nullable|string'
        ]);
        $school->update($request->all());
        return redirect()->route('schools.index')->with("msg", __('messages.record_updated'));
    }

    /**
     * Remove the specified resource from storage.
     */
    public function destroy($locale, School $school)
    {
        $school->delete();
        return redirect()->back()->with("msg", __('messages.record_deleted'));
    }
    public function storeFromSelect(Request $request)
    {
        $validator = Validator::make($request->all(), [
            'country_id' => 'required',
            'province_id' => 'required',
            'district_id' => 'required',
            'name' => 'required',
        ]);
        if ($validator->fails()) {
            return response()->json([
                'errors' => $validator->errors(),
                'status' => 'validation-error',
            ], 422);
        }

        $school = School::create([
            'address_type_id' => $request->country_id == 1 ? 1 : 2,
            'province_id' => $request->province_id,
            'district_id' => $request->district_id,
            'name' => $request->name,
            'village' => '',
            'status' => 'through_select'
        ]);

        return response()->json([
            'request' => $request->all(),
            'name' => $school->name,
            'id' => $school->id,
        ]);
    }
    public function importFromExcel(Request $request)
    {
        $request->validate([
            'excel_file' => 'required|required|mimes:xlsx,csv,xls|max:10240'
        ]);

        $file = request()->file('excel_file');

        $import = new SchoolImport;

        // Import the file
        Excel::import($import, $request->file('excel_file'));

        $invalidRows = $import->getInvalidRows();
        // dd($invalidRows);
        // If there are invalid rows, save them to a file
        if (!empty($invalidRows)) {
            $fileName = $import->saveInvalidRecordsToFile();

            // Show error message with download link
            return redirect()->back()->with([
                'error' => __('messages.error_uploading_excel'),
                'download_link' => $fileName,
            ]);
        }

        return redirect()->back()->with('msg', 'imported successfully');
    }
    public function downloadInvalidFile($locale, $fileName)
    {

        $filePath = storage_path('app/public/excel_error/' . $fileName);

        return response()->download($filePath)->deleteFileAfterSend(true);
    }
}
the end of school
